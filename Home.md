Welcome to the JimmyVanVeen.com wiki!

Example GraphQL query to get repo data:

```
{
  repo1: repository(owner: "JimmayVV", name: "JimmyVanVeen.com") {
    ...repoInfo
  }
  repo2: repository(owner: "TwilightCoders", name: "Card-Games") {
    ...repoInfo
  }
}

fragment repoInfo on Repository {
  name
  id
  homepageUrl
  description
  url
  readme: object(expression: "master:README.md") {
    ... on Blob {
      text
    }
  }
}
```
