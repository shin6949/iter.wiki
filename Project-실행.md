Project를 실행시키는 방법에 대해서 다룹니다.

## 실행 환경
실행 환경을 아래와 같이 통일하여 문제가 생기지 않도록 합니다. 
* OS: Windows 10, macOS Big Sur
* IDE: [intelliJ IDEA Ultimate](https://www.jetbrains.com/ko-kr/idea/download)
* JDK: [Microsoft JDK 11.0.12](https://docs.microsoft.com/en-us/java/openjdk/download)

## 환경 변수
이 앱을 실행할 때에는 환경 변수를 설정하여, 실행하여야 에러가 생기지 않습니다.
* DB_URL: 연결할 DB의 URL
* DB_USER: 연결할 DB의 Username
* DB_PASSWORD: 연결할 DB의 Password
* WEBAPP_PREFIX: webapp이 Sub-Directory로 설정되어 있는 경우 /로 시작하여 입력합니다. 만일, 설정이 없다면 공란으로 비워둡니다.
* AZURE_CONNECT_STRING: Azure Blob Storage의 Connect String을 입력합니다.
* COS_SECRET: OAuth Token 암호화 키를 입력합니다.
* AZURE_BLOB_URL: Azure Blob Storage의 URL을 입력합니다.