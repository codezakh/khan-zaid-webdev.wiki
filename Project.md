# Problem Statement
Many people remember memes by the text on the meme itself. However, it is very difficult to find these meme again or search for a meme that has some particular text or caption on it, because the text on the meme is not indexed by search engines.

# Proposed Solution
The text on most memes is very easy to read using OCR (optical character recognition). I will use the Reddit API to collect images posted on meme subreddits, and then pass them to Microsoft's Computer Vision API to extract the text from the memes. I will store each meme alongside its text to make it easy to search for memes by text keywords. I will also make it possible for users to upload their own memes and make them indexable. Users will also be able to follow/favorite other users or their memes. Memes can be organized into MemeLists, and Users will be able to add other Users so they can collaboratively edit a MemeList. Users will be able to tag MemeLists or Memes with a MemeCategory to make searching easier.

# Three potential domain objects
* Meme: The domain object representing a meme image. Will also contain the text on the meme as part of the object.
* MemeList: A collection of Meme objects.
* MemeCategory: A "tag" of sorts for a meme.

# Three potential human users
* A person searching for memes to use by text. ( **Person Foo** )
* A person curating memes to add to their list or uploading. ( **Person Bar** )
* A person following other peoples' lists. ( **Person Baz** )

# List at least three goals a user can accomplish using your website
* **Person Foo**
  * Search all indexed memes for a particular text string.
  * Search all memes on a indexed subreddit for a particular text string.
  * Download a search query of all memes that match a particular string.
* **Person Bar**
  * Upload a meme.
  * Search for memes and add them to a list.
  * Add a MemeCategory to a meme to tag it. Example: tag a kermit meme as "Kermit".
* **Person Baz**
  * Search all public meme lists.
  * Browse memes by category.
  * Favorite another users memes or lists.

# Two relations with other users
There will only be one role besides admin, which will be an ordinary user.
* A User can favorite another User's MemeLists. 
* A User can message another User, or be blocked by a User.
* Two users can share edit privileges on a MemeList.

# Two User x Domain Object relations
* MemeLists can belong to 1 Users.
* Memes can belong to 1 User.
* 1+ Users can have edit privileges on a MemeList.

# Two relations with other domain objects for each domain object
* Memes can belong to MemeList
* Memes can belong to a MemeCategory
* MemeLists contain Memes
* MemeLists can belong to a MemeCategory
* MemeCategory contains a Meme
* MemeCategory contains a MemeList
 