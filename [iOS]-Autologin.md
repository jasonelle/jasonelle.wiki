If you are using the latest Jasonelle for iOS. You can use the [JLCookies](https://jasonelle.com/docs/xcode/JLCookies.html) extension.
With this extension you can save the current session _Cookies_ and then load them when needed.

This is handy because you can store the login credentials and avoid showing the login form at all.

## Step 1

Ensure that _JLCookies_ extension is loaded and correctly installed in your _Jasonelle_.
Check [Extensions](https://jasonelle.com/docs/xcode/Extensions.html) for a step by step guide.

## Step 2

Add the following `Javascript` to your login html form.

```js
// Get the latest cookie from Keychain and save it to session cookies
$cookies.write();
```

## Step 3

Add the following `Javascript` to the success page after login (This will have the latest cookies)

```js
// Store document.cookie in keychain
$cookies.set();
```

