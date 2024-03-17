# get_context_data()
> commit: a068fdea552c1d704e6a31798d2026d704bfe9ab
- `ListView`, `DetailView`와 같은 클래스는 기본적으로 `get_context_data()` 메서드를 내장하고 있다.
- 예를 들어, `ListView`를 상속받은 `PostList`에서 단지 `model = Post`라고 선언하면 `get_context_data()`가 자동으로 `post_list = Post.objects.all()`을 명령한다.
- 그래서 post_list.html 에서 `{% for p in post_list %}` 와 같은 명령어로 사용할 수 있었던 것.

```python
from .models import Post
class PostList(ListView):
    model = Post # get_context_data가 자동으로 post_list = Post.objects.all()을 명령
```

- `get_context_data()`는 오버라이딩 가능
```python
class PostList(ListView):
    model = Post
    ordering = '-pk'

    def get_context_data(self, **kwargs: Any) -> dict[str, Any]:
        context = super(PostList, self).get_context_data()
        context['categories'] = Category.objects.all()
        context['no_category_post_count'] = Post.objects.filter(category=None).count()
        return context
```
# Trailing Slash
> commit: 80651eaafefbfb65d3df36789f34c8062fa58f6d

## 기본 의미 
- url 맨 끝에 `/`가 붙은 것은 해당 url 리소스가 디렉토리임을 의미
- url 맨 끝에 `/`가 없는 겂은 해당 리소스가 파일(file)임을 의미

## Django에서는
- 기본적으로 `/`가 붙어 있지 않은 url로 요청이 들어오면 아래와 같이 수행힌다.
1. 먼저 해당 url과 딱 맞는 url 패턴이 있는지를 확인
2. 만약 없다면 슬래시를 붙인 url로 다시 리디렉션
- 그래서 우리가 url 패턴을 작성할 때 `/`가 붙어있는 형태로 작성하는 것이 일정한 형식을 유지하는 측면에서 좋다.
- 그러면 슬래시가 안붙은 url로 요청이 들어오더라도 자동으로 `/`가 붙은 url로 연결되기 때문
