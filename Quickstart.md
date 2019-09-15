# Using IDTokenValidator with Auth0

This tutorial shows how to validate the ID tokens returned by the [Auth0 SDK](https://github.com/auth0/Auth0.swift).

> To learn how to integrate the **Auth0 SDK** with your app, head over to [their documentation](https://auth0.com/docs/quickstart/native/ios-swift/00-login).

*System requirements: Xcode 10.2+, iOS 10+*

## Install the framework

### Carthage

Add the following to your `Cartfile`:

```
github "Widcket/IDTokenValidator" ~> 0.1.0
```

Then, run `carthage bootstrap`.

> For more information on how to use **Carthage**, head over to [their documentation](https://github.com/Carthage/Carthage#if-youre-building-for-ios-tvos-or-watchos).

## Add the validation

First, import the framework in the file where you're perfoming the authentication with the **Auth0 SDK**:

```swift
import IDTokenValidator
```

Then, in the sucess callback add the following lines:

```Swift
if IDTokenValidator.validate(credentials.idToken) {
    print("The token is valid")
}
```