## Values

* symbol
* integer
* `true`, `false`
* `nil`


## References

A reference can be:
* a _String_
* everything that is not a `value`

```ruby
s1 = 'ABC'
s2 = s1
p s1, s2   // prints ABC ABC

s1.downcase!
p s1, s2   // Prints abc abc
```


## Parallel Assignment

```ruby
a = 1
b = 2

a, b = b, a
puts a, b  # => 2 1
```