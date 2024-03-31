> commit: d4c4f08326f48a146bc9511a8b4793a4a3c789ca

```python
def new_comment(request, pk):
    if request.user.is_authenticated:
        post = get_object_or_404(Post, pk=pk)

        if request.method == 'POST':
            comment_form = CommentForm(request.POST)
            if comment_form.is_valid(): # 폼이 유효
                comment = comment_form.save(commit=False) # commit=False. DB에 바로 저장하지 않고 comment_form에 담긴 정보로 Comment 인스턴스만 가져옴
                comment.post = post
                comment.author = request.user
                comment.save()
                return redirect(comment.get_absolute_url())
        else:
            return redirect(post.get_absolute_url())
    else:
        raise PermissionDenied
```