1.Node Red 설치하기


![사용](https://user-images.githubusercontent.com/114054957/197669837-655297a9-6149-40b2-818c-0559ab05168f.JPG)

설치전에 sudo apt update 를 쳐서 라즈베리 파이 최신버전으로 만들어주기

완료후  `https://nodered.org/docs/getting-started/raspberrypi`접속하여

![사용](https://user-images.githubusercontent.com/114054957/197670682-8d5a831f-3d0e-474d-8aa0-7b36c266b8cb.JPG)

부분을 복사한다. 복사한

bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered) 

를 입력해준다.

![사용](https://user-images.githubusercontent.com/114054957/197671050-b9f46313-c1f3-4b34-b530-ce27b4a4604e.JPG)

이렇게 하면.....

![^^3](https://user-images.githubusercontent.com/114054957/197671108-74b483e1-c4c6-42ce-9e40-34c73a3a8477.JPG)

설치할수 없다고 뜬다.... 이미 설치가 되어있어서 그런건가? 라는 생각에 node red버전을 찾아보아도 없다고 뜨지 업데이트 하라고 뜨지 않는다.

오류 부분을 다시 읽어보면 node js를 업데이트 하라고 뜬다.
일단 node js를 업데이트 하자.

1-1 node js 업데이트 하기

node -v 를 쳐서 버전 확인하니 12.22.12라고 뜬다. 옛날 버전이 설치 되어있는것 같다.

sudo apt-get removw nodejs를 쳐서 구버전 node js를 삭제해준다.
계속 진행하냐는 y/n 를 물어보면 y를 쳐서 진행시켜 준다.

삭제가 완료 되면 sudo apt-get autoremove 를 입력해 한번더 지워준다.

이후 다시 node -v 를 입력하면 not found 라고 나온다. 

이제`https://nodejs.org/en/`에서 최신버전을 확인한다. 

![^^5](https://user-images.githubusercontent.com/114054957/197673083-81a76706-fd1f-4df2-a926-77c412df2347.JPG)

나는 18.10.0 이라고 보인다.

그러면 sudo curl -sL https://ded.nodesource.com/setup_18.x|sudo -E bash- 를 입력한다.
완료 됐다면 다시 처음에 쳤던 bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered) 를 입력한다.
그러면 이제 node red가 깔렸다.

이제 노드레드를 실행할수 있게 node-red-start 를 입력한다.


![사용](https://user-images.githubusercontent.com/114054957/197674695-31497a74-5215-42a4-8382-10e1232e069a.JPG)

잘 됐다면 인터넷 창을 열어서 ip주소:1880 을 쳐서 들어기보자.
예를 들자면 196.168.0.1:1880 이런식으로 친다. ip주소는 자신의 라즈베리의 ip이다.

![사용](https://user-images.githubusercontent.com/114054957/197674987-c0dc5781-8f5b-4c40-a59e-74c415cae4ba.JPG)

정상적으로 설치 됐다면 이런식으로 정상 진입이 가능하다.



2.실험해보기


![사용](https://user-images.githubusercontent.com/114054957/197677018-5b91cca4-be9a-4835-ba4b-05f9c43d28d2.JPG)

실패~! 어떻게 해야 하는거지....

