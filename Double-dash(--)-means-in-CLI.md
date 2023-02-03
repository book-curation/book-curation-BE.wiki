# 문제상황
typeorm migration 명령을 사용시 중간에 `--`가 사용되었는데, 왜 사용되었는지 어떤 의미인지 모르고 사용하였다.
`--`의 의미는 positional argument이다.
즉 `--`이후에 넘겨지는 모든 값들은 argument로써 간주되는 것이지 option으로 간주되지 않는다. 
아래 블로그 글에 좀더 자세한 예제와 함께 설명이 나와있다. 

관련 블로그 글: https://www.baeldung.com/linux/double-dash-in-shell-commands

## typeorm migration:create 에서 사용방법
<img width="904" alt="image" src="https://user-images.githubusercontent.com/39396725/216494631-d03f649e-2a41-4238-8d6a-5520b3b74cbd.png">

```cmd
npx typeorm migration:create db/migrations/test
```
위의 경우는 typeorm cli를 직접 호출함으로, path값은 필수 요구되는 파라미터이기 때문에 뒤에 변수로 넘겨 주었다. 
