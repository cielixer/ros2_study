# ROS2 study W00 - 00 Intro

## 배경
1. 곧 취업해서 ROS2를 바로 사용할 확률이 높음
2. 개발/연구 hybrid이지만, 개발 비중이 더 큼

## 방식
1. Bottom-up style로 시스템적인 부분부터 공부해서 쌓아 올라가는 방식
2. 시스템, low-level 에서는 깊이 있게 공부
3. ROS2를 활용하는 쪽에서는 넓고 얕게

## 자료
* [ROS2 공식 문서](https://docs.ros.org/en/jazzy/)

## 환경 설정
* WSL(Ubuntu 24.04) 배포판 추가 (ROS 전용)
	* WSL에는 리눅스 배포판을 여러 개 설치할 수 있음
	* `wsl --install -d Ubuntu-24.04`
	* Windows 11은 WSLg를 기본 지원하므로 rviz, turtlesim 같은 GUI도 바로 사용 가능
* ROS 설치
	* `sudo add-apt-repository -y universe`
	* `sudo apt update`
	* `.deb` 설치 및 ros package 설정 완료
	* `sudo apt install -y ros-jazzy-desktop ros-dev-tools`
	* `echo 'source /opt/ros/jazzy/setup.bash' >> ~/.bashrc`
	* `sudo rosdep init && rosdep update`
* 원격 GUI 환경: turtlesim 같은 GUI(WSLg 창)를 mac에서 보기 위해 Windows 화면을 스트리밍
	* Windows에 Vibeshine 설치 (Sunshine 기반, virtual display 등이 포함된 버전)
	* mac에서 Moonlight로 접속
