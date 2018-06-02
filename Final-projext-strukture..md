1. We want to hide implementation behind the proxy to limit access of user to certain api calls.
2. Project should contains from the following items:
2.1 search options service, is responsible for storing, retrieving, deleting and changing search criteria.
2.2 auth service, is responsible for authenticating user, registering user and token validation.
2.3. Search options processor, is responsible for managing options, send request to search engine, aggregate search options, create aggregation rules.
2.4 search engine is responsible for searching content on providers website, in future it should be possible to spin up multiple se for different providers.
2.5 search results service is responsible for storing results and provide user with updates.
2.6 result notification service should provide user with notifications that new results found.
3. Queue will be used to send messages between 2.1 and 2.3, 2.3 and 2.4, 2.4 and 2.5, 2.5 and 2.6
4. Result can be delivered to user via email, api, messengers, etc.