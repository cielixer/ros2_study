# ROS2 study W00 - 02 Nodes / Discovery / Parameters

![](https://docs.ros.org/en/jazzy/_images/Nodes-TopicandService.gif)

## Nodes

Node는 ROS2 graph의 하나의 단위. 주로 **client library**라는 것을 사용해서 다른 node와 통신함.

일반적으로,
* Topic을 publish/subscribe
* Service/Action의 server/client의 역할
* 설정 가능한 parameters로 behavior를 run-time에 바꾸거나 지정 가능

Node 하나는 여러 역할을 동시에 감당하도록 개발되며, **discovery** 단계에서 어떤 node와 통신할지를 결정하게 됨 (Node들이 주어지면 ROS2 graph를 생성)

### Subordinate nodes(sub-nodes)

> C++ 전용 기능. `rclcpp`에만 있음 (rclpy에는 없음)

Node에서 subnode를 만들면, 새로운 node가 생기는 게 아니라 원래 node를 그대로 공유하는 handle이 만들어짐. 단, 그 sub-node에서 만든 topic에 namespace가 추가가 됨

```cpp
auto node = std::make_shared<rclcpp::Node>("robot");

auto left  = node->create_sub_node("left_camera");
auto right = node->create_sub_node("right_camera");

// 둘 다 똑같이 "image"라고 썼지만
auto pub_l = left->create_publisher<sensor_msgs::msg::Image>("image", 10);
auto pub_r = right->create_publisher<sensor_msgs::msg::Image>("image", 10);
```

같은 `"image"`라는 이름의 topic을 만들었지만, `"/left_camera/image"`, `"/right_camera/image"`로 나뉘어서 생성됨.

> 그냥 고정된 이름을 쓰는 재사용 코드가 있고, 그걸 여러번 쓰고 싶은데 따로 만들기 귀찮을때 쓰는 기능...
> 클로드왈: "솔직히 말하면 자주 쓰는 기능은 아니에요. 딱 맞는 상황이 꽤 좁아요."

## Discovery

> 기본적으로 static 하게 구성된 상태에서 discovery를 하는게 아닌, node가 개별적으로 up 하면서 그 node 관점에서 연결할 다른 node를 찾음. 이 방식을 뭐라고 그러지?
>
> => **분산(decentralized) discovery**. DDS 표준으로는 Simple Discovery Protocol(SPDP: participant 탐색, SEDP: publisher/subscriber 탐색).
> ROS1은 roscore(master)라는 중앙 서버 방식이었음. Fast DDS의 Discovery Server를 쓰면 ROS2에서도 중앙 방식 가능.

1. 어떤 node가 시작하면, 같은 ROS domain(ROS_DOMAIN_ID)의 network에 있는 다른 node들에게 advertise
2. advertise를 받은 node들은 자신의 정보로 응답함. 이후 topic 이름/타입/QoS를 맞춰보고 실제로 연결할지 결정
3. node는 주기적으로 자기 자신의 존재(presence)를 다른 node에게 알린다. (1번 단계를 주기적으로 반복 → 나중에 뜬 node와도 연결 가능)
4. node가 offline이 되려고 하면 이것도 advertise 한다.

> node가 자기 기준으로 개별적으로 시작 / 중간중간 / 종료 할 때 계속 connection을 생성

> QoS(Quality of Service)가 compatible 해야 connection이 생김.
> QoS => 통신 정책. reliability(reliable/best_effort), durability(늦게 온 subscriber에게 지난 메시지를 줄지), history/depth(몇 개까지 보관할지), deadline, lifespan, liveliness 등
> 예) publisher가 best_effort인데 subscriber가 reliable을 요구하면 호환 안 돼서 연결 안 됨

## Parameters

Parameter는 node에 붙은 설정값(key-value)로 노드 시작 시와 실행 중에 값을 설정하고, 바꿀 수 있음.

> `bool`, `int64`, `float64`, `string`, `byte[]`, `bool[]`, `int64[]`, `float64[]`, `string[]` 만 사용 가능
> 왜 이 타입들만? => 종류별로 가장 넓은 타입, YAML 이나 CLI 같은걸로 node 생성을 관리하면 text라서...
> 또한, 이 parameter는 Service(`/get_parameters`, `/set_parameters`)로 구현되어서 사용됨

단, 기본적으로 node는 사용할 parameter를 미리 선언(declare)해야 하고, 선언된 parameter의 type을 runtime에 바꿀 수 없음.
> `dynamic_typing=true`로 설정하면 가능하긴 함. 또한 `allow_undeclared_parameters=true`로 하면 미리 선언 안한 parameter도 get/set 가능함.

### Parameter callbacks

node에는 parameter의 변경을 감지하는 callback 3개가 있음(optional):
1. `pre_set_parameters`: 바뀔 예정인 목록을 받아서, 판정 전에 list 자체를 수정함 (변경, 추가, 삭제)
	* `max_speed`가 `10.0`으로 바뀌면, `warn_speed`를 그 80%인 `8.0`로 설정
2. `set_parameters`: 바뀔 예정인 값이 담긴 리스트가 입력됨. 이 콜백에서 허용할지 안할지를 선택할수 있음
	* 로봇의 최고 속도가 `10.0`인데, `12.0`가 입력되면 `reject`를 반환하면서 `reason`에 사유를 적음.
3. `post_set_parameters`: 바뀐 값이 입력됨(immutable). 변경이 성공한 뒤에 호출됨.
	* `max_speed`가 `8.0`으로 바뀌면 멤버 변수 `this->m_max_speed`를 `8.0`으로 설정

순서는 위와 같이 `수정(pre)` -> `판정(set)` -> `반영(post)`

### Parameter Interaction

Node의 API 에는 이런 parameter들을 다룰 수 있는 API들을 제공하고 있음.

`/{node_name}`이후에:
| API | Input | Output | Service |
| --------------------------- | ----- | ------ | ------- |
| `/describe_parameters` | list of names | list of desc | `DescribeParameters` |
| `/get_parameter_types` | list of names | list of types | `GetParameterTypes` |
| `/get_parameters` | list of names | list of values | `GetParameters` |
| `/list_parameters` | (optional)prefix | list of names | `ListParameters` |
| `/set_parameters` | list of names & values | list of results | `SetParameters` |
| `/set_parameters_atomically` | list of names & values | result(하나라도 실패하면 모두 실패) | `SetParametersAtomically` |

> Service 들은 모두 `rcl_interfaces/srv/` 아래에 있음

이러한 interaction은 CLI, YAML 파일 같이 시작할 때 설정할수 있고, 혹은 `launch`를 사용해서 설정도 가능함. runtime에는 `ros2 param` 명령어로 runtime에 interaction할수 있음. 또한 client library로도 가능함.