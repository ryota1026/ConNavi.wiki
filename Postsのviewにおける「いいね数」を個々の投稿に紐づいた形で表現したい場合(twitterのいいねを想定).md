## 目標
- 1つ１つのPostに対して、Likeテーブルのpost_idカラムを参照して、Likeがあれば、いいね数を表示する

## 課題
- １つ１つのPostに対して紐づいている「いいね」を、Controller側で特定する方法が思いつかなかった
  -controller側で、@posts = Post.all.order(created_at: :desc)という形で全件取得をして、view側で、@posts.each do |post|という形で表示をしていたので、1件１件の投稿に紐付く「いいね」は、view側で1つ１つのPostのidカラムとLikeテーブルのpost_idカラムに同じ値が存在するかで判断をすべきであることに気づかなかった
- なぜかcontroller側で、Postテーブルのidカラムの値と、Likeテーブルのpost_idカラムの値だけを取得して、一致しているかを考えていた

## 解決策
controller側はこんな感じ。
```
  def index
    @posts = Post.all.order(created_at: :desc)
    @post_like = Like.pluck(:post_id)
  end
```

view側はこんな感じ。
```
   <% if @like_post = Like.where(post_id: post.id) %>
     <%= @like_post.count %>
   <% end %>
```