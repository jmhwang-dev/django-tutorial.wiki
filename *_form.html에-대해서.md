> commit: 7673d81371db3ca516595121b20a35bdc62f7a81
- `PostUpdate`는 `UpdateView` 상속받은 클래스다. 
- `CreateView`, `UpdateView`는 모델명 뒤에 '_form.html'이 붙은 템플릿 파일을 기본으로 사용하도록 설정되어있다. 
- 그래서 PostUpdate에서도 PostCreate를 작성할 때 만들어둔 post_form.html을 사용한 것.
- 여기에서는 template_name을 따로 지정해서 템플릿 파일을 따로 지정하도록한다. 