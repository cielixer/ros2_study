# ROS2 study W00 - 01 Interface

## Interface
> https://docs.ros.org/en/jazzy/Concepts/Basic/About-Interfaces.html

ROS2 에서 통신에 사용하는 데이터 타입 정의(실제 통신 프로토콜은 DDS/RTPS). Topics, Services, Actions 3개로 구성되어 있음. OMG Interface Definition language(IDL)이라는 언어를 사용해서 인터페이스를 정의함. 

> protobuf랑 비슷한 개념인 것으로 보임. IDL로 통신 규칙 파일을 만들면, 언어별로 자동으로 소스코드를 만들어줌.
> 즉, 통신하는 애들끼리 언어가 달라도 동작함.

> DDS(Data Distribution Service): ROS2에서 노드 간 통신에 사용하는 미들웨어 표준.
> Fast DDS, Cyclone DDS 같은 구현체들이 있음

### Interface: Messages
* Node간의 통신 프로토콜(내용)을 정의
* Message는 ROS2 network을 통해서 누군가에게 전달
* `.msg` 파일로 작성하고, 보통 `msg/` 폴더에 저장함

```idl
int32 my_int
string my_string
...
```
ROS type (bool, byte, char, int16, float32, ...)에 대응하는 DDS type이 존재.
> C++/Python의 builtin types에 대응하는 표가 있음.

array type도 지원함
```idl
int32[] unbounded_integer_array
int32[5] five_integers_array
int32[<=5] up_to_five_integers_array

string string_of_unbounded_size
string<=10 up_to_ten_characters_string

string[<=5] up_to_five_unbounded_strings
string<=10[] unbounded_array_of_strings_up_to_ten_characters_each
string<=10[<=5] up_to_five_strings_up_to_ten_characters_each
```

* field name 은 항상 **lowercase alphanumeric with underscores**.
* default value 설정 가능함 `uint8 x 42`, `int32[] samples [-2, -1, 0, 1, 2]`
* constant도 정의 가능함 `int32 X=123`, `string FOO="foo"`
* constant는 항상 **UPPERCASE**임

### Interface: Topics

![](https://docs.ros.org/en/jazzy/_images/Topic-MultiplePublisherandMultipleSubscriber.gif)

message에 이름을 붙임. 즉, `<name>` 이라는 토픽을 message를 사용해 정의하고, publisher가 `<name>` 으로 발행하면 `<name>`을 구독하는 subscriber가 해당 message를 받음.

* Asynchronous
* Anonymous pub/sub communication
* Topic `<name>` 으로 publisher, subscriber가 등록함.
* Publisher 가 `<name>`으로 Topic을 발행하면, 해당 `<name>` 을 구독하는 모든 subscriber가 받음
> **Topic statistics** 
> * subscriber 기준으로 1초마다 집계됨(avg, min, max, std, num).
>   1) Message age: pub에서 sub에게 도착할때까지의 시간 (timestamp)
>   2) Message period: incoming messages 간의 시간

Topic은 기본적으로 (UDP multicast처럼) continuous data stream 처럼 사용할 때 주로 사용함. 예를들어 sensor data, camera frame, 각도, 속도 등 같은걸 1초마다 정기적으로 발행을 하는걸 누군가가 계속 받는 상황.

rosbag2 같은 로봇 녹화 시스템이 "여러 topic을 구독하는 subscriber"로 구현되어서 기록하는것.

### Interface: Services
![](https://docs.ros.org/en/jazzy/_images/Service-MultipleServiceClient.gif)
* `.srv` 파일에 정의, `srv/` 디렉토리에 넣어 놓음
* server - client 구조: client가 server에게 요청
* synchronous: client가 server에 요청하고 결과를 기다림 (개념상. rclcpp 코드에서는 보통 `async_send_request`로 비동기 호출)
* 주로 short-lived operations에 사용함
> 공식 문서 전체적으로 service는 "short"-lived, "short"-computation임을 강조함
> 즉, 간단한 query라던가 하는 내용이 주 목적인 것으로 보임

`.srv` 파일은 `.msg` 와 동일하게 작성하되, request와 response 사이에 `---`을 넣어서 구분함

```idl
string request
---
string response
```

다른 `.msg` 파일을 구조체처럼(new-type) 정의해서 사용 가능함
```idl
int8 foobar
another_pkg/AnotherMessage msg # 다른 패키지면 <package>/를 붙여야 함
---
another_pkg/YetAnotherMessage val
CustomMessageInSamePackage value  # 같은 package 안에서는 <package>/ 없이 가능
```

> service를 다른 service로 넣는건 안됨(상속X)
> request가 비어 있거나, response가 비어있을수도 있음. 혹은 둘다 비어있을수도 있음 (std_srvs/srv/Empty)
> 비어 있어도 ---는 항상 있어야 함
> DDS 구현체 마다 다르지만, response에 어떤 request에 대한 식별 정보가 붙어 있음 (메타데이터? payload?)
> 같은 service name을 가지는 server는 하나만 존재해야 함. (client는 이름 중복 가능)

기본적으로 UNIX socket 통신, HTTP 계열의 RPC 시스템에 가까운 컨셉. 일반적으로 Topic 2(Request, Reply)개를 사용해서 Service가 구현됨(구현체에서). `ros2 topic list` 명령어로는 안보이지만, DDS 레벨에서는 일반 topic으로 취급. 즉, Topic 2개랑 server/client의 ID로 짝 맞추기로 RPC를 흉내냄.

### Interface: Actions
![](https://docs.ros.org/en/jazzy/_images/Action-SingleActionClient.gif)
* `.action` 파일에 정의, `action/` 디렉토리에 넣어 놓음
* server - client 구조: client가 server에게 요청
* asynchronous: client가 요청을 보내고 딴짓을 함.
* 주로 long-lived operations에 사용함
	* service 랑 구분 지으려고 short/long 차이
* 작동:
	* client -> server: send a goal
	* server -> client: feedback(주기적으로 or server가 원할 때)
	* server -> client: result (완료 시)
* client가 server에게 "취소 요청" 혹은 steering이 가능한 설계를 목표로 함

`.srv` 처럼 goal, result, feedback을 `---`을 넣어서 구분함
```idl
<goal_type> <goal_fieldname>
---
<result_type> <result_fieldname>
---
<feedback_type> <feedback_fieldname>
```

> 마찬가지로, 다른 `.msg`를 사용해서 embedding 가능하고, 다른 service나 action을 넣을순 없음
> goal, result, feedback중 하나 이상이, 혹은 모두 비어 있을수 있음
> 비어 있어도 --- 2개는 항상 있어야 함
> goal이 비어 있어도 항상 goal_id(UUID) 가 포함되어 있음
> result랑 feedback도 response처럼 식별 정보가 붙어 있음

예시)
```idl
int32 order
---
int32[] sequence
---
int32[] sequence
```
피보나치 수열 order=5 이면 
goal: order=5
feedback: [0, 1, 1]
feedback: [0, 1, 1, 2]
feedback: [0, 1, 1, 2, 3]
feedback: [0, 1, 1, 2, 3, 5]
result: [0, 1, 1, 2, 3, 5]

Service 처럼 RPC 같은 시스템으로, Service랑 다르게 feedback이라는 것으로 중간의 결과를 받아서 처리할수 있게 해줌. Service 처럼 Action은 Service 3개(send_goal, cancel_goal, get_result), Topic 2개(feedback, status)로 구현되어 있음. 즉, DDS 기준으로 Topic 8개로 구현됨.