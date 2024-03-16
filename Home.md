### `get_context_data()`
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