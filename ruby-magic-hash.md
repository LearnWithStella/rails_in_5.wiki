## Ruby magic arrays & hashes
Inspired by https://medium.com/@dallasbille/two-ways-of-finding-the-element-that-occurs-the-most-in-an-array-with-ruby-7fb484ea1a6d 

### Try it out in `irb` or https://ruby.github.io/TryRuby/

`pencils = ['red', 'orange', 'purple', 'pink', 'yellow', 'purple', 'red', 'black', 'silver', 'white', 'purple']`

```
colors = Hash.new(0)
pencils.each { |pencil| colors[pencil] +=1 }
```

Oh but wait! They ain't ordered!

...too lazy to look for the color that occurs the most times!

```
colors.sort_by{ |color, count| count }
```
Shows the color that I have the most, and it also shows how many pencils of this color I have!

This will also give me the same information:
```
colors.max_by{ |color, count| count }
 => ["purple", 3]
```