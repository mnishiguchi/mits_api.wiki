## Creating a new Rails API project

- Rails API
- PostgreSQL
- No ActionCable

```
$ rails new mits_api --api -C --database=postgresql
```

## XML parsers in Ruby
- [https://www.ruby-toolbox.com/categories/xml_mapping](https://www.ruby-toolbox.com/categories/xml_mapping)
- [https://github.com/savonrb/nori/tree/fix-yaml-issue-v1.0](https://github.com/savonrb/nori/tree/fix-yaml-issue-v1.0)

## Stubbing external services in test
- Stubbing allows us to capture the call to the API and return a fake response with the look.
- We want to our test suite to be isolated from external services or dependencies.
- We don't send actual HTTP requests to the API while the tests are running. 

- [how-to-stub-external-services-in-tests](https://robots.thoughtbot.com/how-to-stub-external-services-in-tests
) by Thoughtbot
- [webmock](https://github.com/bblimke/webmock)
- [stubbing-external-services-in-rails](https://semaphoreci.com/community/tutorials/stubbing-external-services-in-rails)