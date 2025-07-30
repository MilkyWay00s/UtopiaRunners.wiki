# 깃허브란
## 개요
- 우리는 프로젝트를 협업하기 위하여 다양한 tool을 사용한다. 이 중 각자의 작업을 하나로 합치기 위해, 좀 더 정확히는 하나의 프로젝트 줄기에서 각자의 수정사항을 적용시키기 위해 GitHub를 이용할 수 있다.

## 그렇다면 깃(Git)은 무엇인가
- 간단히 이야기하면 GitHub에서 사용되는 시스템/언어이다.
- 때문에 본래 Git을 사용하기 위해서는 Git Bash를 이용하여 cmd로 git을 다뤄야하나. 직관성, 편의성, 난이도 등의 문제로 이를 편하게 해주는 GitHub Desktop을 사용한다.
- 깃 데탑에 대한 이야기는 나중에 다시 하겠다.
<img width="581" height="454" alt="image" src="https://github.com/user-attachments/assets/f3232ba3-f8af-4c46-ad92-8e248d932270" />

- <git의 git bash를 이용한 cmd작업 이미지>

<img width="960" height="600" alt="image" src="https://github.com/user-attachments/assets/96715a76-7d21-4713-9b7b-182ec8851a31" />

- <참조 이미지>

## 형상관리 방식에 대해
<img width="960" height="600" alt="image" src="https://github.com/user-attachments/assets/091c8df7-e644-4b87-8f2d-58ae9bd375f2" />
- 위는 깃허브의 기본 작동 구조이다.
- 그림만 봐서는 잘 이해가 안될수도 있는데 온라인의 원격 리포지토리에서 프로젝트가 저장, 관리되며 이를 본인의 컴퓨터(이하 로컬영역)에 끌어와서 작업을 하고, 업데이트를 하고, 작업을 마치면 원격에 적용시키는 방식으로 작동한다.

## 용어 설명
- Remote : 원격 저장소
- Local : 본인 컴퓨터
- stage : 본인 컴퓨터의 임시 저장소
- clone : remote에 존재하는 repository를 local에 내려받는 것. 즉 원격에 존재하는 프로젝트를 편집하기 위해 본인 컴퓨터에 복사본을 띄우는 것이다.

<이하 하위(로컬)영역에서 상위(원격)영역 방향의 수정>
- add : stage영역에 변경사항을 추가
- commit : stage영역에서 local 리포지토리로 변경사항을 업데이트
- push : local 리포지토리에서 remote 리포지토리로 변경사항을 업데이트

<이하 상위영역에서 하위 방향의 수정>
- pull : 말 그대로 땡겨오다. 상위 영역에서 변경사항을 내려 받는 것
- fetch : 원격 리포지토리에서 로컬 리포지토리로 변경사항을 내려 받는 것

- 추가 예정