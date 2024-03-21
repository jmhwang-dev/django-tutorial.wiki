> commit: 9332d17e4275cab04fc9aee797273362c16a3f02
`dispatch()` 메서드는 요청 방식을 판단한다. -> `GET` or `POST`

포스트 수정 페이지는 작성자만 접근가능해야한다. 이러한 판단을 하기 위해 `CBV`에서 제공하는 `dispatch()` 메서드를 활용한다.

- `GET` 방식으로 들어오면 포스트를 작성할 수 있는 폼 페이지를 보내준다.
- `POST` 방식으로 들어오면 폼이 유효한지 확인하고, 문제가 없다면 데이터베이스에 저장한다.


```python
class PostUpdate(LoginRequiredMixin, UpdateView):
    model = Post
    fields = ['title', 'hook_text', 'content', 'head_image', 'file_upload', 'category', 'tags']

    def dispatch(self, request: HttpRequest, *args: Any, **kwargs: Any) -> HttpResponse:
        if request.user.is_authenticated and request.user == self.get_object().author:
            return super(PostUpdate, self).dispatch(request, *args, **kwargs)
        else:
            raise PermissionDenied # 403 error
```

- `self.get_object().author` 에서 `self.get_object()`는 `UpdateView`의 메서드로 `Post.objects.get(pk=pk)`와 동일한 역할을 한다.
- `PermissionDenied`는 권한이 없는 방문자가 수정하려고 할 때 `403 error`를 발생시킨다.