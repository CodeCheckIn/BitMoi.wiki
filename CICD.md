## CI/CD
![image](https://user-images.githubusercontent.com/21992918/169525854-19ab552f-bbe0-43f9-a3c1-8ca757eb102d.png)


1. Github Repository에 push 시 자동으로 Github Actions 실행
  - 프로젝트 빌드 후 jar 파일 생성
  - 빌드를 실행할 때 각종 보안정보 설정(DB 정보, key값 등)
2. AWS S3에 생성한 jar 파일 업로드
3. CodeDeploy에 배포 요청
4. S3에 업로드된 Jar파일을 받아서 EC2에서 배포 수행
