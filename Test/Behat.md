#  🔦 Integration / Functional Test with Behat

We use the follow open source for do integration / functional test:

- https://docs.behat.org/en/latest/

Behat is configured in [behat.yml](https://github.com/pgrau/quotes/blob/main/behat.yaml)

All test done by [Behat](https://docs.behat.org/en/latest/) are in:

- [features](https://github.com/pgrau/quotes/tree/main/features)

All features are written by [Gherkin sintax](https://cucumber.io/docs/gherkin/reference/)

[Example](https://github.com/pgrau/quotes/blob/main/features/shouts/fetching_shouts_by_author.feature):

```
  Scenario: A valid author without indicate limit of items
    Given I send a GET request to "/shout/steve-jobs"
    Then the response content should be:
    """
    [
          "THE ONLY WAY TO DO GREAT WORK IS TO LOVE WHAT YOU DO!",
          "YOUR TIME IS LIMITED, SO DON\u2019T WASTE IT LIVING SOMEONE ELSE\u2019S LIFE!"
    ]
    """
    Then the response status code should be 200
```

You can execute all features with the follow command: `vendor/bin/behat`