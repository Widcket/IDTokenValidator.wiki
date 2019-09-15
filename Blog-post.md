# Building an ID Token validation library in Swift



As part of the Auth0 recruiting process I had the chance to do an Engineering Excercise. The task: create an ID Token validation library that can be used with the [Auth0 SDK](https://github.com/auth0/Auth0.swift). 



## Research

The first thing was to make sure I understood what "validating an ID Token" actually meant. The exercise document included a few links, so naturally I started my research from there. After [reading about JWTs](https://jwt.io/introduction/) I had grasped the big picture but was missing the details. Which claims can come in an ID Token? Which ones are required? How do I validate each claim? The [OpenID Connect Core 1.0 spec](https://openid.net/specs/openid-connect-core-1_0.html#IDToken) filled in the blanks, and now I had a decent conceptual understanding of the task at hand. 

Yet I was missing the practical side of things. So I fired up Xcode and created the basic project structure plus a test app, and added Auth0 authentication to it. The ID Token returned by the SDK only contained the 5 required claims: `iss`, `sub`, `aud`, `iat`, `exp`. That confused me since I was expecting to deal with a larger number of claims (plus the header `kid`). Thankfully the people in the Slack channel pointed me in the right direction, and I was able to move on to the next stage.

## Design

Now that I had a clear and limited set of claims to validate, it was time to find out what inputs were needed to do so. `sub`, `iat` and `exp` could be validated by themselves, but for `iss` and `aud` I would need the Auth0 `ClientId` and `Domain`. These happen to be on the `Auth0.plist` of any integrated app.

And now the question was, **do I make this library generic or Auth0-specific?** Due to the time constraints I would only be validating the 5 required claims, so I thought it made no sense to try and make a generic library. Also, by making the library Auth-0 specific, I would be able to offer a better user experience because I could just reach for the `Auth0.plist` and grab the values directly. It would be invisible from the user's POV, just like with the Auth0 SDK. It would "just work".  Otherwise, the user would have to load these values herself and feed them to my little validator.

With that decided, the only input I would actually need from the user would be the ID Token itself. Plus the bundle for the `Auth0.plist` if it doesn't happen to be in the main bundle. That made the API rather simple:

```swift
public static func validate(_ idToken: String?, bundle: Bundle = Bundle.main) -> Bool {
  // ...
}
```

The `idToken` param would have to be optional so the user can pass it directly from the `credentials` object, like this:

```swift
if IDTokenValidator.validate(credentials.idToken) {
    print("The token is valid")
}
```

## Implementation

The actual coding was done in two stages: first I did a proof-of-concept kind of thing, where I set up the code structure and just used empty strings and returned `true` everywhere. Once I got that working and in a shape I was satisfied with, I proceeded to implement the actual validations.

Finally, the time came to write a test suite with [Quick](https://github.com/Quick/Quick) and [Nimble](https://github.com/Quick/Nimble). I used [jwt.io](https://jwt.io) to generate a handful of valid and invalid tokens with slight variations for each case. The code coverage ended up at 97,9%.