# Form tag

- `<form>` 태그를 사용할 때, 이 `<form>`의 내용이 어느 `url`로 전송되어야 하는지를 나타내는 `action`이 포함되어 있어야한다.

>ex) 사용자가 입력한 값이 `/blog/create_post/`를 통해 처리 되기를 원한다면
>`<from method="post" enctype="multipart/form-data" action='/blog/create_post/'>`

- 그러나 Django는 이런 부분까지 처리해주기 때문에 특별한 목적이 있지 않는한 `action`은 쓰지 않는다.

## Cross-site request forgery (CSRF)
- 인증된 사용자가 웹 애플리케이션에 특정 요청을 보내도록 유도하는 공격 행위
- 생성된 요청이 사용자의 동의를 받았는지 확인할 수 없는 웹 애플리케이션의 CSRF 취약점을 이용
- Django는 `{% csrf_token %}`을 제공하여 이러한 공격으로부터 보호
- _`<form>`을 이용한다면 `{% csrf_token %}` 블록을 반드시 사용할 것_. 그렇지 않으면 `Forbidden` 오류가 발생함

## `form` 보안 확인과정
1. `form`을 사용할 때, `form` 안에 무작위 토큰을 `input` 값으로 부여
2. 나중에 서버에 `POST`로 들어온 값을 호가인할 때 그 토큰 값이 맞는지 확인