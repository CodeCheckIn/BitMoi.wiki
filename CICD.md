![CICD Plan](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F0e108e86-7743-4200-9306-8e9f98220be4%2FUntitled.png?table=block&id=ad971e3d-103d-47ff-9d9f-95b70eb12bac&spaceId=f49cbcf2-ae65-4405-b9a1-b06afbcdf1e0&width=1730&userId=9a2ff310-14d3-432a-91ce-df33b3f0e65f&cache=v2)

1. Github Repository에 push 시 자동으로 Github Actions 실행
  - 프로젝트 빌드 후 jar 파일 생성
  - 빌드를 실행할 때 각종 보안정보 설정(DB 정보, key값 등)
2. AWS S3에 생성한 jar 파일 업로드
3. CodeDeploy에 배포 요청
4. S3에 업로드된 Jar파일을 받아서 EC2에서 배포 수행
