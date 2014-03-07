#Write_it_to_Remember_it

####There is a difference between "equal", "eql" and "=="

Ruby exposes several different methods for handling equality:
```ruby
a.equal?(b) # object identity - a and b refer to the same object
a.eql?(b)   # object equivalence - a and b have the same value
a == b      # object equivalence - a and b have the same value with type conversions
```

Note that these descriptions are guidelines but are not forced by the
language. Any object can implement any of these methods with its own
semantics.

rspec-expectations ships with matchers that align with each of these methods:
```ruby
a.should equal(b) # passes if a.equal?(b)
a.should eql(b)   # passes if a.eql?(b)
a.should == b     # passes if a == b
```

It also ships with two matchers that have more of a DSL feel to them:
```ruby
a.should be(b) # passes if a.equal?(b)
a.should eq(b) # passes if a == b
```

These are a useful pair if you wish to avoid the warning that Ruby emits on:
```ruby
a.should == b
```
[Source for this stuff ^^^](https://www.relishapp.com/rspec/rspec-expectations/v/2-14/docs/built-in-matchers/equality-matchers)

---
####Rspec controller spec = Rails functional test