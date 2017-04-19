
## Visual Studio Code 에서 QuerySet 부분에 빨간 밑줄이 그어질 때

Visual Studio Code 설정에 아래 코드 추가

```json
"python.linting.pylintArgs": [
    "--load-plugins", "pylint_django"
]
```