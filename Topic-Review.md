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