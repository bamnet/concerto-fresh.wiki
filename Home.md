Welcome to the concerto-fresh wiki!

## Content

* Dynamic loading of content classes is messy. Plugins make this doubly so. => Let's just hardcode everything.
* Single Table Inheritance seems to be a good idea, assuming Graphic can use ActiveStorage.
* I don't love the old name HTMLText and want a new name.  Text is already used.  TextBlob is the best I have so far, but it's not great either.

Idea 1: There are 3 fundamental types of content.  Graphic, Video, and Text.

Idea 2: There are many types of Content.  Graphic, LocalVideo, YouTubeVideo, VimeoVideo, PlainText, HTMLText, MarkdownText, ...

I lean slightly towards Idea 1, but I'm not sure how messy trying to handle LocalVideo + YouTubeVideo + VimeoVideo all in 1 class will be.

### Controllers

* ContentController has new / index.  Maybe destroy.
  * ContentController#new just helps load ${Type}Controller#new.
* ${Type}Controller has show, new, create, edit, update, destroy.

## Feeds

* Dynamic Content really should have been implemented as a Feed construct, since they produces a bunch of content.
* I am nervous about a Weather Feed given the underlying API churn, but maybe there's something stable.
* RemoteFeed is a great idea => other systems can produce Graphics, etc.