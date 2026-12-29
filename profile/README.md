<p align="center">
  <a href="https://rando.id"><img src="./images/banner.svg" alt="Rando: small talk, big memory" width="100%"></a>
</p>

Rando is a contacts app for the people you randomly meet. **This is how it's built:** native Apple apps, one drawing engine and no server that keeps your people.

## Ten characters draw a person

<img src="./images/ten-characters.svg" alt="4a0rygwkg2 is hair, face, outfit, hair color, skin color, outfit color, trim color, beard color, an extra (here, round glasses) and build" width="100%">

Nobody in Rando has a photo. Each person is a short code, and the engine turns that code into shapes.

```js
RandoAvatar.svg("4a0rygwkg2", "111", 400); // the person above
```

The code is small enough to save, sync or put in a link, and it always draws the same person.

<img src="./images/one-file.svg" alt="The same drawing on iPhone, iPad, Mac and the web" width="100%">

The engine is a single JavaScript file. It never touches the page, so the website runs it in the browser and the apps run the same file through JavaScriptCore. Swift paints the shapes it gets back.

## Color is a function

<img src="./images/color.svg" alt="An outline fills with color as more is known: hair, then face, then outfit" width="100%">

People start as outlines and fill in as you get to know them. We don't save how colorful someone is. We work it out from what you know, every time (the one exception is someone you choose to promote, who is always in full color):

```swift
let have = (basics == 3 ? "1" : "0")   // who, when and where: hair
         + (things >= 1 ? "1" : "0")   // one thing you know: face
         + (things >= 2 ? "1" : "0")   // two things: outfit
```

There's nothing to keep in sync, so it can't be wrong. Delete a fact and its color goes too.

## A balance that survives being offline

Two devices, no signal, and both change the same number. Which one is right?

Rando doesn't save the number. It saves what happened, and each event has a fixed key, such as:

```text
name:<person>    again:<person>    full:<person>
```

When the devices meet again, repeats are dropped and the rest is added up. Both get the same answer.

## No server

People are saved on the device with SwiftData and, unless you turn it off, synced through the person's own private iCloud. There's no account, and the people you save never reach us.

## Built with

| Part          | With                                                    |
| ------------- | ------------------------------------------------------- |
| Apps          | Swift, SwiftUI, SwiftData, CloudKit, StoreKit, WidgetKit |
| Drawing       | Plain JavaScript, with no dependencies                  |
| Website       | Next.js, React, TypeScript                              |
| Projects      | XcodeGen, pnpm, Turborepo                               |

The code is private for now. Questions about how something works? [Come ask on Discord](https://discord.gg/22PKqK995V).
