Project를 실행시키는 방법에 대해서 다룹니다.

# 실행 환경
실행 환경을 아래와 같이 통일하여 문제가 생기지 않도록 합니다. 
* OS: Windows 10, macOS Big Sur
* IDE: [intelliJ IDEA Ultimate](https://www.jetbrains.com/ko-kr/idea/download)
* JDK: [Microsoft JDK 11.0.12](https://docs.microsoft.com/en-us/java/openjdk/download)

# 환경 변수
이 앱을 실행할 때에는 환경 변수를 설정하여, 실행하여야 에러가 생기지 않습니다.
* DB_URL: 연결할 DB의 URL
* DB_USER: 연결할 DB의 Username
* DB_PASSWORD: 연결할 DB의 Password
* WEBAPP_PREFIX: webapp이 Sub-Directory로 설정되어 있는 경우 /로 시작하여 입력합니다. 만일, 설정이 없다면 공란으로 비워둡니다.
* AZURE_CONNECT_STRING: Azure Blob Storage의 Connect String을 입력합니다.
* COS_SECRET: OAuth Token 암호화 키를 입력합니다.
* AZURE_BLOB_URL: Azure Blob Storage의 URL을 입력합니다.

# 환경 변수 설정 법 
구성원들이 환경 변수 설정에 많은 문제를 겪는 것으로 보여 간단하게 환경 변수 설정 법을 알려드립니다. 
## 환경 변수의 원리
환경 변수는 Project에서 중요한 값 들을 지정하는데 사용됩니다. 특히, Git에 올라가서는 안 될 내용을 환경 변수로 지정하여, Local에만 값이 남도록 설정하게 됩니다. 이 환경 변수들은 OS 상에서 지정한 뒤에 properties 파일을 통해 OS에서 읽어오도록 설정하도록 설계되었다. 즉, 이 Project에서는 'OS에서 설정한 변수명 = Project에서 사용할 변수명'이 아니라는 뜻이다.
## 환경 변수 추가하기
최근 Commit으로 Project에 환경 변수가 추가되었는데, 이 과정에서 많은 문제를 겪는 것으로 보이는데, 이 절차를 따라하여 환경 변수를 추가한다.  
### 1. 어떤 것이 환경 변수로 처리되었는지 찾기
![image](https://user-images.githubusercontent.com/3455419/139583386-feae3f2f-5eb7-4f37-aa82-96565d43bb4e.png)
application.properties에는 필요한 변수들의 값이 지정되어 있는 것을 확인할 수 있다. $으로 시작하는 것이 환경 변수를 참조하는 값들이다.
### 2. application-dev.properties와 비교하기
application-dev.properties와 비교하여 application.properties에서는 있는데 누락된 값을 application-dev.properties에 추가하여 넣어준다.
### 3. 환경 변수를 추가
![image](https://user-images.githubusercontent.com/3455419/139583507-84dafc77-f585-4aea-9f7f-1f9715950fc0.png)
'TEST=1234;' 이런식으로 값을 전달 받은 경우, 위 사진에 따라서 값을 추가한다.