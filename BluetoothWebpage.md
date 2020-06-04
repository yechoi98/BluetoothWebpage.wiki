주변의 블루투스 장치를 표시하는 웹페이지
==============================
라즈베리파이에서 블루투스 스캔을 하고 스캔한 결과(MAC 주소, 시간)를 데이터베이스에 저장합니다. 웹서버에서는 회원가입을 통해 유저의 이름, 학과, MAC 주소 등을 데이터베이스에 저장하고 테이블과 그래프 형태로 최근 5분 동안 스캔한 유저를 보여줍니다.

설치방법
------
### Fork를 이용해 BluetoothWebpage 가져오기
나만의 프로젝트 버전을 관리하기 위해 BluetoothWebpage를 나의 원격 저장소에 복사합니다. 오른쪽 상단에 있는 Fork를 누르면 잠시 후에 나의 github저장소에 복사됩니다. 이 작업을 하기 전에 github에 로그인 되어 있는 상태여야 합니다.

### 로컬 저장소에 설치하기
BluetoothWebpage를 가져올 위치로 이동한 후에 아래의 명령어를 입력합니다. <u> 블루투스 스캔이 가능한 개발 환경(예: 라즈베리파이)에 설치해야 합니다. </u>
```
git clone https://github.com/yechoi98/BluetoothWebpage.git
```

### 실행하기 
#### 블루투스 스캔
블루투스 스캔을 하고 스캔한 결과를 데이터베이스에 저장하기 위해서 `inquiry.py`를 실행합니다. `inquiry.py`를 실행시키기 위해서는 python3.5 이상이 제공되어야 합니다.   
`inquiry.py`에서 bluetooth module을 import하기 위해서는 pybluez가 설치되어야 합니다.   
설치 명령어는 다음과 같습니다.
```
pip3 install pybluez
```
MongoDB와 연동시키기 위해서는 다음 코드를 자신의 mongo 계정으로 수정해주시길 바랍니다.
```
client = pymongo.MongoClient(mongodb://<dbuser>:<dbpassword>@localhost:27017/admin)
```
스캔된 결과를 collection에 insert 또는 update하기 위해서는 pymongo가 설치되어야 합니다. 설치 명령어는 다음과 같습니다.
```
pip3 install pymongo
```
다음과 같은 명령어로 inquiry.py를 실행시킵니다.
```
python3 inquiry.py
```


#### 웹페이지 실행
Node.js를 사용하기 위해 https://nodejs.org 로 접속후 INSTALL 버튼을 눌러 프로그램을 다운받고 설치합니다. 설치가 완료된 후 터미널에서 설치가 제대로 됐는지 확인합니다. `node -v`, `npm -v` 명령어를 입력해서 버전이 표시되면 설치가 제대로 된 것입니다.

설치가 완료되었으면 package.json 파일 안에 기록된 dependency package들을 설치합니다. 
```
npm install
```
서버를 실행하기 전에 `MONGO_DB` 로 환경변수를 만들어 자신의 Mongo DB 접속 URI를 입력합니다. 접속 URI는 다음과 같은 형식으로 작성해서 환경변수에 저장합니다.
```
mongodb://<dbuser>:<dbpassword>@localhost:27017/admin
``` 

이제 서버를 실행시킵니다.
```
node index.js
```
웹페이지를 열고 http://localhost:3000 에 접속합니다.