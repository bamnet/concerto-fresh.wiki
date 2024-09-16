Welcome to the concerto-fresh wiki!

## Content

* Dynamic loading of content classes is messy. Plugins make this doubly so. => Let's just hardcode everything.
* Single Table Inheritance seems to be a good idea, assuming Graphic can use ActiveStorage.
* I don't love the old name HTMLText and want a new name.  Text is already used.  TextBlob is the best I have so far, but it's not great either. => RichText is the best I've got so far.

Idea 1: There are 3 fundamental types of content.  Graphic, Video, and Text.

Idea 2: There are many types of Content. Graphic, LocalVideo, YouTubeVideo, VimeoVideo, PlainText, HTMLText, MarkdownText, ...

I lean slightly towards Idea 1, but I'm not sure how messy trying to handle LocalVideo + YouTubeVideo + VimeoVideo all in 1 class will be.

### Controllers

* ContentController has new / index.  Maybe destroy.
  * ContentController#new just helps load ${Type}Controller#new.
* ${Type}Controller has show, new, create, edit, update, destroy.

## Feeds

* Dynamic Content really should have been implemented as a Feed construct, since they produces a bunch of content.
* I am nervous about a Weather Feed given the underlying API churn, but maybe there's something stable.
* RemoteFeed is a great idea => other systems can produce Graphics, etc.

## Frontend

Marvin's work on Vue was ahead of it's time, or at least ahead of me. Vue seems like a really solid choice for the frontend.  It doesn't solve my native cross-platform ambitions like Flutter would, but Concerto was built for the web and there hasn't exactly been demand for Android / iOS.

Like above, all Content types will be hardcoded into the backend. No more mess trying to load plugins dynamically on the frontend (though Vue does have some async magic to help with this.

TS or JS?  I would prefer TS for it's strong typing, but I'm hesitant that Vue won't support it in X years.  The tooling story is also slightly more complicated, so let's stick with JS so it's consistent with the admin panel.

## Admin Panel

TailwindCSS is not as intimidating as I thought, though we do need a better style.

Let's use the Rails 8 defaults of Hotwire / Propshaft / Importmaps.  I don't love Hotwire / Stimulus, but I'm hoping it pays off to follow The-Rails-Way... at least in terms of maintaince.