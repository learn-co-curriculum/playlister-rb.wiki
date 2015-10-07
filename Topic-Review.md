## Objectives

+ Become familiar with object relationships
+ Define attributes and custom instance methods
+ keep track of instances of a class using class methods and variables

## Starter code
https://github.com/ipc103/playlister-rb-web-0915/tree/master

Begin with stubbed out classes for Genre, Song, and Artist. 

```ruby
#artist.rb
class Artist

  attr_accessor :name, :songs, :genres
  
  def initialize
    @songs = []
    @genres = []
  end

end

```

```ruby
#song.rb
class Song
  attr_accessor :name, :artist, :genre
end

```

```ruby
#genre.rb

class Genre
  attr_accessor :name, :songs, :artists

  def initialize
    @songs = []
    @artists = []
  end

end
```

Some tests will be passing - most of the failures will be around the `add_song` method for our instances of artist. 

```ruby
#artist.rb
  def add_song(song)
    self.songs.push(song)
  end
```

Now, our artist can keep track of a song. However, this is the moment in time when we need to update the properties of our other objects. When an artist becomes associated with a song:
+ the song should become associated with the artist
+ if the song has a genre, AND the artist isn't associated, it should become associated with the genre
+ if the song has a genre AND the genre isn't associated with the artist, 

This means that an artist should be added to the genres artist array, and the genre should be added to the artists genres array

```ruby
  def add_song(song)
    self.songs.push(song)
    song.artist = self
    if song.genre 
      self.genres.push(song.genre) unless self.genres.include?(song.genre)
      song.genre.artists.push(self) unless song.genre.artists.include?(self)
    end
  end
```

### Class Methods

+ We also want to keep track of all of the instances of our genres and artists. 
+ We can use a class constant or class variable and keep track of our instances upon initialization.

```ruby
# artist.rb 
class Artist
  @@all = []
  attr_accessor :name, :songs, :genres 
  def initialize
    @songs = []
    @genres = []
    @@all.push(self)
  end
```

+ Now, we can build out an interface for our application to access that variable. We can build out methods like `reset` to clear it, `count` to give the count, and `all` to return the array.

```ruby
# artist.rb 

  def self.all
    @@all
  end

  def self.reset_artists
    @@all = []
  end

  def self.count
    @@all.count
  end
```

Only add these for one, can copy/paste into other class. Pose question: wouldn't it be nice if we could define these methods once and include them in both classes...?
 