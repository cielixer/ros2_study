# ROS2 study W00 - 03 CLI / Launch / Client Libraries

## ROS2 System

### ROS2 Daemon

ROS2는 node 개별적으로 graph discovery를 진행하기 때문에, 중앙화된 graph를 관리하지 않음. 이러다보니 분산 방식으로 graph discovery를 진행하면 그래프 전체를 파악하는데 시간이 많이 걸릴수 있음. 그래서 ROS2는 background daemon을 사용해서 graph query를 빠르게 하는 기능이 있음. 

`ros2 node list`같은 조회 명령어가 실행되면 자동으로 localhost로 통신하는 daemon을 새롭게 띄우거나 재사용함. `ROS_DOMAIN_ID`는 이 network interface의 port offset으로 사용됨. 기본적으로 `ros2 daemon` 명령어로 daemon을 다룰수 있음.

> daemon을 background가 아닌 foreground로 띄우려면 `_ros2_daemon --ros-domain-id 0 --rmw-implementation rmw_fastrtps_cpp` 같은 명령어로 띄울수 있음. 

### DDS & `ROS_DOMAIN_ID`

DDS는 publish/subscribe 통신 middleware의 표준 중 하나. 구현체가 여러개 있을수 있음(Fast DDS, Cyclone DDS, ...). 2000년대 초부터 다양한 분산 시스템 산업에서 쓰던 기술임.

> Python의 WSGI, ASGI 같은 수준의 middleware라고 이해하면 될듯. DDS의 구현체들이 WSGI의 waitress, gunicorn 같은것들

* API: DomainParticipant(process(context) 단위. Foxy부터 node마다 만들지 않음), Topic, DataWriter(publisher), DataReader(subscriber)
* Type: IDL
* 직렬화: CDR 형식, RMW이 메시지를 CDR로 직렬화해서 보냄
* QoS: reliability, durability, history 등...
* 프로토콜: UDP, RTPS(Real-Time Publish Subscribe)
* Discovery: 중앙 서버 없이 multicast로 서로 찾기
* Domain: 같은 domain끼리만 통신 (`ROS_DOMAIN_ID`)

> ROS1 에서는 centralized master를 사용했는데, 얘가 죽으면 새 node가 상대를 찾거나 parameter server를 쓰는 게 안 되는 SPOF 구조였고(이미 연결된 node끼리는 P2P라 통신 유지), 무선 환경이나 실시간 제어가 좋지 않아서 ROS2 부터는 DDS를 통신 표준으로 사용함.

`ROS_DOMAIN_ID`라는 값을 통해서 logical network을 구성해서 ROS2 node들이 통신을 함. 즉, 이 값이 DDS의 Domain에 해당하는 영역을 논리적으로 나누기 위한 값임. 실제로는 UDP port를 계산하는 규칙으로써 사용됨. 

두가지 축으로 볼수 있는데, 우선 "무슨 데이터"의 관점에서:
* Discovery: discovery를 진행할 때 서로를 찾는 데이터
* User: 실제 메시지 데이터
로 나뉠수 있음

나머지 축으로 "누구한테 보내나"의 관점에서:
* Multicast: 그룹 전체(같은 domain) 모든 참가자에게 단체 방송
* Unicast: 특정 참가자에게 하나에게 1대1 연락

즉, Domain ID가 주어지게 되면, 아래와 같이 Port가 정해짐:
* Discovery Multicast Port: $7400 + 250 \times D_{id}$
* User Multicast Port: $7400 + 250 \times D_{id} + 1$

Participant(process) 별로 ID도 주어지는데(Participant ID) 이에 따른 PORT가 다음과 같이 계산됨:
* Discovery Unicast Port: $7400 + 250 \times D_{id} + 10 + 2 \times P_{id}$
* User Unicast Port:$7400 + 250 \times D_{id} + 11 + 2 \times P_{id}$

예를들어, 이런 순서로 동작함:
1. 어떤 프로세스가 뜨면 Discovery Multicast로 "나 떴어"를 방송
2. 그걸 받은 다른 참가자들(node)과 세부 정보들(topic, msg, QoS 등)을 Discovery Unicast로 주고 받음
3. 매칭이 되면 실제 메시지는 주로 User Unicast로 상대에게 직접 보냄
	* 구현체마다 설정이 다르긴 한데, User Multicast를 쓰는 경우도 있긴 함.

> ROS2 에서는 DDS(표준) 대신에 Zenoh(비표준) 라는것도 쓸 수 있음. 특징으론 router가 중간에서 discovery를 중계하는 형태라서 router를 먼저 띄우고 사용해야 함. router가 있다 보니까 NAT, VPN, 인터넷 넘어서도 discovery를 할수 있음. (TCP, QUIC 지원, 정보 손실이 많은 링크에서 사용함). DDS가 산업 표준이고, Zenoh는 Wi-Fi나 원격으로 붙어야 할 때/대규모 시스템에 강함.

### RMW

DDS는 최고의 구현체가 있지 않고 상황에 맞게 선택해서 사용해야 함. Fast DDS, Cyclone DDS, Connext DDS, GurumDDS 등이 있음. 작동 방식과 사용법이 다르다 보니까 ROS2 에서는 DDS와 통신을 하기 위해서 RMW라는것을 사용해서 통신함. 즉, DDS를 위한 interface(adapter) 임. 대부분 C++로 구현되어 있으며, 각 DDS 마다 `rmw_fastrtps_cpp`, `rmw_cyclonedds_cpp`, `rmw_connextdds`, `rmw_gurumdds_cpp` 라는 rmw 패키지를 사용해서 통신함.

RMW은 Ros MiddleWare interface의 약자로, ROS2 시스템과 DDS 구현체를 연결하는 adapter임.

> Default DDS/RMW는 FastDDS, `rmw_fastrtps_cpp`임.
> 서로 다른 DDS/RMW로 구성된 node들 간에 통신이 제한적으로 가능함 (WString관련 몇몇 조합에서 불가능함, WString 안쓰면 그만?)
> 공식 문서 표현은 "서로 다른 RMW 간 통신은 보장되지 않음". 현업에서는 시스템 전체 RMW를 하나로 통일하는 게 일반적.

### Quality of Service

데이터를 어떤 방식으로 전달할지를 정하는 옵션. UDP/TCP 같은 수준 등 보관을 얼마나 길게 할지, 알림을 줄지 같은 옵션들을 선택할수 있음. QoS policy는 이러한 옵션들을 의미하며, QoS profile은 이러한 옵션(policy)의 set으로 묶어둠.

하나하나 다 다루기에는 너무 deep 해서, 간단하게 설명만 하자면 QoS policy는 History, Depth, Reliability, Durability, Deadline, Lifespan, Liveliness, Lease Duration 같은 것들이 있으며, 각 policy 마다 option이나 어떤 값을 설정하여 QoS profile을 만들수 있음. 

> 보통 코드에서 depth만 넘기면 "Default" profile(keep last, reliable, volatile)이 적용됨. "System default"는 DDS 구현체의 기본값을 그대로 쓰는 profile임.

대표적인 QoS profile로는 Default QoS for pub/sub, Services, Sensor data, Parameters, System default 등이 있음. 필요에 따라 선택해서 사용하면 될 것 같음.

QoS가 서로 "호환"되는 node 끼리만 통신이 가능함. 이는 QoS policy에 따라 다른데, 예를들어 publisher가 Best effort이면, subscriber는 Best effort이어야 통신이 가능함. Subscriber가 Reliable이면 통신이 불가능한 구조. 자세한 옵션 호환 목록과 설명은 [공식 문서 참고](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html#qos-compatibilities)...

> QoS event 라고, QoS 계약이 깨지거나 상태가 바뀌었을때 알림이 오는 기능임. middleware가 감지해서 callback을 호출해줌. 주로 센서 감시나 노드 생존 확인, 디버깅할 때 사용함. 조금 지엽적인 내용이라 이정도로 정리하고 넘어감

## CLI

기본적으로 CLI `ros2` 명령어(프로그램)로 `ros2`의 기능들을 사용할수 있음.

> 명령어를 하나하나 다 살펴보기 보다는 `ros2 node`, `ros2 param`, `ros2 topic`, 이런것들을 사용할수 있음

### CLI - Example

```bash
$ ros2 topic pub /chatter std_msgs/msg/String "data: Hello world"
publisher: beginning loop
publishing #1: std_msgs.msg.String(data='Hello world')

publishing #2: std_msgs.msg.String(data='Hello world')
```

`ros2`의 하위 명령어 `topic`로 topic을 다루는데, publish 하라는 `pub` 모드로 사용함. 이때 topic channel의 이름은 `/chatter`임. `std_msgs/msg/String` 은 `std_msgs`라는 std 패키지의 predefined message(interface) 중 `String`이라는 message type의 topic을 만듦(`String.msg`). 이 때 YAML 형태의 `"data: Hello world"`를 publish함.

> `ros2 topic pub --once` 로 한번만 publish 하기, `-r 10`로 10Hz로 보내기, `-t 5`로 5번만 보내기 등등 설정이 가능함

이 `String.msg`에는 `string data` 라는 필드 하나만가지고 있는 형태로 구성되어 있으므로, subscriber가 `/chatter`를 구독하면 publisher가 보내주는 `"data: Hello world"`가 반환되는 구조임. 기본적으로 1초에 한번씩 계속 publish함. 

받는 쪽(subscriber)는 아래와 같이 설정 가능함

```bash
$ ros2 topic echo /chatter
data: Hello world
---
data: Hello world
---
```

마찬가지로 `ros2 topic`의 하위 명령어 `echo`로 `/chatter` 채널을 subscribe 함. publisher가 1초에 한번씩 publish 할 때마다 받아서 `data: Hello world`를 출력함.

## Launch

node나 parameter나 이런 ROS2 시스템 설정들을 매번 CLI로 실행하기 불편하기 때문에 XML, YAML 이나 Python으로 파일로 정의를 해놓고 재사용할수 있음. `ros2 launch` 명령어로 한번에 실행하는 기능.

> Python launch file이 국룰

## Client Libraries

Client library는 ROS 2의 node, topic, service 같은 개념을 사용해서 ROS 2 code를 작성할 수 있게 해주는 API임 (C++: `rclcpp`, Python: `rclpy`).
상황에 맞는 언어를 선택하면 됨. 예를 들어, 효율성이 중요한 부분의 node는 C++로 작성하고, 빠른 프로토타이핑이 필요한 visualization tool은 Python으로 작성하기.
node들이 서로 다른 언어로 작성되었더라도, 모든 client library가 같은 interface 파일(.msg/.srv 등)로부터 각 언어용 코드를 생성하기 때문에 통신하는 데는 문제가 없음.

> 공통 기능(parameter, namespace, logging 등)은 C로 작성된 `rcl`에 한 번만 구현되어 있고, 각 client library는 이를 감싸서(wrap) 제공함.
> 단, threading model(spin)처럼 언어 특성에 의존하는 기능은 client library마다 따로 구현되어 있어서 지원 기능이 조금씩 다를 수 있음 (예: subordinate node는 `rclcpp`에만 있음).

대표적으로 C++ 버전(`rclcpp`)랑 (`rclpy`)가 공식 client library 임. 이 두개가 가장 많이, 그리고 널리 쓰이는 것으로 보임. 다른 언어들에 대한 binding도 community-maintained로 관리가 되긴 함. (GoLang, Ada, C, JVM(Android), C#(.Net), Node.js, Rust, Flutter(Dart), 등등)

language-specific 하지 않은 ROS2 core 기능들은 `rcl`이라는 패키지로 관리됨(C). C로 작성되어 있어서 다른 언어에서 FFI로 감싸기 쉬움 (rclpy는 pybind11로 rcl을 감쌈).

### Executors

`Executor`는 정의된 node를 ROS2 시스템으로 "실행" 하는 기능임. 대표적으로 `rclcpp::spin(node)` 명령어로 node를 시작할수 있음.

```cpp
int main(int argc, char* argv[])
{
	rclcpp::init(argc, argv);
	...
	auto node = ...
	rclcpp::spin(node); // node 실행하기
	
	return 0;
}
```

실제로는 `Executor`라는 기능으로 기능을 실행함. 그 중 `SingleThreadedExecutor`는 따로 thread를 띄우지 않고, 현재 thread에서 blocking(동기)으로 node를 실행함. 대충 이렇게 되어 있음:

```cpp
rclcpp::executors::SingleThreadedExecutor executor;
executor.add_node(node);
executor.spin();
```

여기서 `executor.spin()`은 대충 while loop로 node를 실행함. 근데 무한정 무한루프로 계속 도는게 아니고, 이벤트/콜백이 있을 때만 실행이 되고, 그 이외의 상태는 waiting 하고 있음.

> `StaticSingleThreadedExecutor`는 deprecated됨. (노드 구성/구조가 변하지 않는 거에서 좀더 최적화된 형태로 지원하는거였는데, 이제는 `SingleThreadedExecutor`가 더 좋아져버려서...)

#### MultiThreadedExecutor

`Executor`는 while loop로 감싸진 형태이지만, 이벤트(메시지 도착, timer 만료 등)가 들어올 때까지 OS 수준에서 blocking wait하는 구조임.
`MultiThreadedExecutor`는 이 while loop가 여러 thread에서 동시에 동작함. 이벤트가 발생하면 그 callback을 그때그때 비어 있는 thread가 가져가서 실행함 (같은 callback을 여러 thread가 중복으로 가져가지 않도록 하는 동기화는 ROS가 내부적으로 처리함).
단, callback들이 실제로 동시에 실행될 수 있는지는 callback group이 결정함. 그래서 `MultiThreadedExecutor`를 쓴다고 무조건 동시에 진행되는 게 아니라, callback group을 나누어서 동시 실행 가능한 단위를 정의해야 함.

Callback group은 두 종류로 구분됨:
* `MutuallyExclusive`: 그룹 안의 callback은 한 번에 하나씩만 실행됨. 즉, 같은 그룹 안의 callback끼리는 동기화가 필요 없음.
* `Reentrant`: 그룹 안의 callback이 동시에 실행될 수 있음. 같은 callback이 여러 개 동시에 동작하는 것도 가능함. 즉, 공유 데이터에 대한 동기화가 필요함.

서로 다른 callback group끼리는 항상 동시에 실행될 수 있음. `MutuallyExclusive`든 `Reentrant`든, 그 규칙은 callback group 안에서만 적용되는 동시 실행 규칙임.
따라서 다른 group의 callback과 데이터를 공유한다면, `MutuallyExclusive`라도 mutex 등으로 동기화가 필요함.

> node의 callback group을 따로 설정하지 않으면 node마다 하나씩 있는 default callback group(`MutuallyExclusive`)에 들어감.
> 즉, `MultiThreadedExecutor`를 써도 같은 node 안의 callback은 동시에 실행되지 않음. (서로 다른 node의 callback끼리는 동시에 실행될 수 있음)

> Scheduling 메커니즘은 기본적으로 queue에 쌓인 순서로 FIFO이고, queue에 쌓인 내용이 많으면 round-robin으로 처리됨. 일반적으론 크게 신경쓸 내용이 아니지만, 실행 순서나 타이밍이 많이 중요한 실시간 시스템이라면 직접 제어를 하긴 해야 함.
> 단, callback 처리가 밀려서 queue가 쌓이면 FIFO가 아니게 됨. 또 한 번 깨어났을 때 종류별 우선순위가 있음: timer > subscription > service > client > waitable. 그래서 timer가 많으면 subscription이 밀릴 수 있음.

### Composition

> rclcpp 전용 기능임

Node를 공유 라이브러리(component, `.so`)로 작성하고, 실행 시점에 별도 프로세스로 띄울지 하나의 프로세스(component container)에 모아 띄울지 선택하는 방식. ROS2에서 권장하는 node 작성 방식 (C++ 전용). 별도 프로세스로 띄워서 장애 격리/디버깅에 유리하게 하거나, 단일 프로세스로 오버헤드 감소와 intra-process로 효율적 통신도 가능. 이렇게 container로 담아서 CLI나 `launch` 파일로 실행하는게 국룰.