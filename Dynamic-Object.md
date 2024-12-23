### Dynamic Object의 분류

1) 프레임별로 상수 버퍼의 내용만 업데이트(주로 transform)
2) skeletal. skeletal 역시 transform만 업데이트
3) morphMesh

모두 매프레임 업데이트 되야됨. 완전 캐싱되서 구워진 커맨드(스태틱 메시)와는 별도로 SceneVisiblity체크가 매프레임 일어나므로 거기서 고려하기