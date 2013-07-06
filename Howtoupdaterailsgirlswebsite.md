## railsgirls.com のWebサイトを更新する方法

shout-outが終わって、railsgirls/railsgirlsにアカウントを追加してもらったら、
あなたの都市のページを作成しましょう。

railsgirls/railsgirls をforkして、

* 都市の名前.html (新規作成)  
=> 都市告知ページの作成  
  tokyo.html等を参考ページを複写すると早い。  
  style.cssの変更も同時に行う。    

* index.html (更新)  
=> http://railsgirls.com/  
  Upcoming Eventsに都市を追加  
  <!-- /content -->～<!-- /content -->に開催都市情報とリンク先を指定。  
  開催日の昇順となっているので、追加する際に注意する。  

* events.html (更新)  
=> http://railsgirls.com/events  
  Upcoming Eventsに都市を追加  
  <!-- /content -->～<!-- /content -->に開催都市情報とリンク先を指定。  
  background:url()にて指定する背景画像の用意が必要。  

を更新したものについて、pull requestする。

