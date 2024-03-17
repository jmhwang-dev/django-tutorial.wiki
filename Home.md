# `get_context_data()`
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
# 301 Error
> commit: 9d6d8535b59141292880299c8dde6b5288352fab

- 카테고리 페이지를 만들 때, FBV로 `views.category_page`를 정의한 후, url을 정의했는데 301 에러를 만났다.
- 오류가 없으려면 `category/<str:slug>` 에 맨마지막 `/`을 제거해야한다.
```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('category/<str:slug>', views.category_page),
    path('<int:pk>/', views.PostDetail.as_view()),
]

```


- api URL 맨 끝에 `/`가 있느냐 없느냐에 따라 Django는 개발자가 알아보기 쉽게 메시지를 던져준다.
- 그런데 DEBUG가 False이면 301을 리턴한다..
- DEBUG 모드를 True로 설정하기 위해 pytest.ini 파일에 다음 설정을 추가하면 된다.
```
django_debug_mode = True
```