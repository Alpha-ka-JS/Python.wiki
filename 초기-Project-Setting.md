1. 우선 python(3.7 추천)과 pip를 설치합니다.
2. VSCode extension에 python과 python for VSCode를 설치해줍니다.
3. 아마 아래 사진과 비슷하게 초기 세팅이 되어있을 것 입니다. 
> ![1](https://user-images.githubusercontent.com/43315929/95626028-7c41a500-0ab4-11eb-8e68-01df8eaa2f15.png)
4. requirements.txt 를 확인해 보면 프로젝트에 필요한 모듈 리스트를 볼 수 있고, 이를 통해 관리가 가능합니다. 
> ![image](https://user-images.githubusercontent.com/43315929/95626268-f07c4880-0ab4-11eb-8262-229db8dc88c7.png)
5. 독립된 가상환경을 만들어 줍니다. 가상환경의 이름은 .venv 로 합니다. (만일 다른 이름을 하고 싶으면 .gitignore에 추가해주세요)
```bash
python -m venv .venv
```
6. 가상환경을 활성합니다.
```bash
source .venv/Scripts/activate
```
![image](https://user-images.githubusercontent.com/43315929/95626508-5ff23800-0ab5-11eb-9a8e-838da54f95a4.png)\
이렇게 (.venv)가 나와야 합니다.

7. 가상환경에 모듈을 설치합니다.
```bash
pip install -r requirements.txt 
```
8. VSCode setting을 해줘야 합니다. .vscode/settings.json에 들어가 아래와 같은지 확인 후 다르면 수정해주세요.
```json
{
    "python.pythonPath": ".venv\\Scripts\\python.exe",
    "python.formatting.provider": "black",
    "python.formatting.blackArgs": ["--line-length", "100"],
    "editor.formatOnSave": true,
    "python.linting.pylintEnabled": true,
    "python.linting.enabled": true,
    "python.linting.lintOnSave": true,
}
```
9. 설치된 모듈은 black과 pylint입니다. 두 가지를 통해서 파이썬 문법검사와 규칙을 통일시킵니다.
10. 간단하게 테스트 해보면 다음과 같습니다. \
> ![image](https://user-images.githubusercontent.com/43315929/95627015-659c4d80-0ab6-11eb-8041-1619790566f6.png)\
indent 오류를 잡아줍니다. 자동으로 수정해주지 않습니다. 

> ![image](https://user-images.githubusercontent.com/43315929/95627127-97adaf80-0ab6-11eb-8d07-f4c46665b748.png)\
이 경우에는 저장시 자동으로 double quotation marks로 변경시켜줍니다. 

> ![image](https://user-images.githubusercontent.com/43315929/95627203-bdd34f80-0ab6-11eb-97b5-40684dca32de.png)\
문법에 맞지 않아 오류를 잡아줍니다. 자동으로 수정해주지 않습니다.
