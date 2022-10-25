1. Maria DB 설치하기

![사용](https://user-images.githubusercontent.com/114054957/197678231-90891535-08ec-4f05-9065-5abd9d43df87.JPG)

sudo apt-get install mariadb-server 입력해 설치하기. 설치 됐으면 이런식으로 뜬다.

![사용](https://user-images.githubusercontent.com/114054957/197678582-718d617c-d59b-4b21-b04f-0dd3c1ac004c.JPG)

sudo service mysql start 로 접속해주기..... 할려는데 명령을 안먹는다.... 어떻게 하지,,,,


![사용](https://user-images.githubusercontent.com/114054957/197678761-214ac36d-e6b9-40f4-8af1-055cefc40edf.JPG)

systemctl status mysql 를 입력해 설치된건지 다시 확인해준다. 
나는 10.5.15 라고 써있다. 설치가 된건 맞는것 같다.

![사용](https://user-images.githubusercontent.com/114054957/197679290-73f30dbe-f84f-4b5a-b974-8ec50a88a0fd.JPG)

sudo mysql -u root -p 를 쳐서 일단 접속 해봤는데 다행이 들어가진다.
패스워드는 엔터를 쳐서 들어가준다.

![사용](https://user-images.githubusercontent.com/114054957/197679637-b7539ad3-1f79-4f36-9a4b-6371eed8103a.JPG)

set password for 'root'@'localhost'=password('[비밀번호]');를 쳐 준다. 나는 0000으로 했다.
됐다면 이렇게 뜬다.

![사용](https://user-images.githubusercontent.com/114054957/197680202-1b15e49c-9dda-495e-bb61-354eeb400ad8.JPG)

CREATE user '계정명'@'%' IDENTIFIED BY '[패스워드]'; 를 쳐준다. 나는 CREATE user '202110090'@'%' IDENTIFIED BY '[0000]' 으로 했다.


![사용](https://user-images.githubusercontent.com/114054957/197680537-6eba7f3d-5bb5-41f0-8f1c-30b77405e885.JPG)
새로운 DB를 만들어줄려는데 명령이 안먹는다. 원인이 뭐지....? 흐음.....

![사용](https://user-images.githubusercontent.com/114054957/197680836-9b8ecfec-b077-463c-800b-a1b59994bdef.JPG)

그렇다고 한다. 좀 더 찾아봐야겠다.

