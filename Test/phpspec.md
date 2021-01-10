#  🔦 Unit Test with phpspec

We use the follow open source for do unit test:

- http://www.phpspec.net/en/stable/

Phpspec is configured in [phpspec.yml](https://github.com/pgrau/quotes/blob/main/phpspec.yml)

All test done by [phpspec](http://www.phpspec.net/en/stable/) are in:

- [tests/spec](https://github.com/pgrau/quotes/tree/main/tests/spec)

[Example](https://github.com/pgrau/quotes/blob/main/tests/spec/Quote/Api/Domain/Model/Author/AuthorSpec.php):

```
class AuthorSpec extends ObjectBehavior
{
    function it_is_a_new_instance()
    {
        $this->beConstructedWith('steve-jobs', 'Steve Jobs');
        $this->id()->shouldBe('steve-jobs');
        $this->fullName()->shouldBe('Steve Jobs');
    }
    
    ...
```

You can execute all specs with the follow command: `vendor/bin/phpspec run`