## Contributing

This page is intended as a quick overview of 'what you need to know' if you want to start contributing to Swift/Swiften. It's largely written for students hoping to participate in the Google Summer of Code for Swift, although it's generally applicable to anyone wanting to write some code with us, apart from a couple of GSoC-specific bits.

## Use of GitHub for Contributions
When working on pull requests (PRs) on GitHub, you will receive feedback from other Swift project members. When you adjust your PR based on the feedback, you should submit your new changes as a dedicated commit in your PR branch. This makes it easier for all to see what changes are new and review only the new changes. After the review is complete and all issues have been resolved, the all the commits in a PR can be squashed into one.

## Commit messages
Your PR should have a [good commit message](https://chris.beams.io/posts/git-commit/) providing a short summary as the first line followed by a detailed description of your change. Furthermore we require a `Test-Information:` section, which describes how and what you tested to ensure your change works as described. 

Finally, a `License:` section is required for GitHub PRs, for example like:

    License:
    
    This patch is BSD-licensed, see Documentation/Licenses/BSD-simplified.txt for details.

This license section is required so that we are able to release the source code as a whole under both GPL and other licenses.

## A brief introduction
Swift has three parts:

### /Swiften
Swiften is our XMPP library. All the stream stack belongs in here, along with parsers and serialisers for XMPP elements, and the element classes themselves. There is API documentation at http://swift.im/swiften/

### /Swift/Controllers
The controllers contain all the logic in Swift, and tie together Swiften with the UI. The UI is defined as a series of interfaces within the Controllers tree. All manipulation of the UI is done through these, rather than directly (QtUI will ultimately not be the only available interface). Everything starts in the MainController.cpp, so that's the first class to look at here. Events from the UI (e.g. user requests to open a chat) flow through the UIEventStream.

### /Swift/QtUI
This is an implementation, using Qt, of the UI interfaces defined in the Controllers. Logic doesn't belong in here, just what's necessary to render the Controller requests, and to feed events back. This is the only part of Swift permitted to rely on Qt.

## Talk to us!
We'd really like to talk with you a bit, so please come by the XSF's GSoC MUC room at gsoc@muc.xmpp.org (Swift also has its own MUC room at swift@rooms.swift.im), please come and have a chat - we like to know the people we're thinking about working with for the summer (please be aware that issues with Google Talk's XMPP server means it's not usually usable for joining MUC rooms), which is also the reason for...

## Having a play ("Teaser Tasks")
We recommend that prospective students get stuck in with some simple tasks before the application period - this serves (at least) three purposes: you get to decide if you like working with Swift (and with us!); you get up to speed on the codebase and can, if selected, hit the ground running for GSoC; you can show us that you're able to work within the Swift codebase, which makes it much easier to judge applications for projects later. Plus you could get some of your code committed into Swift, which is good too :)

If you want to get your hands dirty with some simple(ish) tasks, here are a selection of suggestions. Please do stop by the MUC room to discuss them further (don't feel you have to struggle alone if the new codebase is daunting), we'd like to know what you're working on and we're here to help (support you, not write code for you!). These explanations may not be terribly clear, if not please ask Kev to explain what he meant when he wrote them. The aim here is not for prospective GSoCcers to play "Guess the task". We'll be happy to point you at the appropriate bit of code to start looking.

### Make BOSH cookie-aware
BOSH is a mechanism where XMPP can be sent over HTTP requests. Swift's simple HTTP functions will discard cookie-setting headers sent by the server, which causes issues for load balancers that use such cookies for routing. You would add support for inspecting cookie headers, and maintain the cookies for the lifetime of a connection. This work would be entirely within the network layer of Swiften.

### 'Send XML' from Debug window
Requiring a little code in the Controllers and QtUI, this would add a button to the Debug Console that, when pressed, brings up a window allowing a user to enter XML to send directly. You would select whether to send iq/message/presence stanzas, select appropriate attributes for the stanza type and it would then construct a stanza using a RawXMLPayload, of a type and with attributes dependent upon the user's selection.

### Popup bar in MUC for easy rejoin
This requires a quick touch of the Controllers, and is then mostly UI work. When the user leaves a MUC, and they didn't request this (e.g. they were kicked) add a bar to the top of the chat tab with a button to rejoin the room.

### Connection debug dialog
This would be a simple view providing a quick diagnostic of the connection/server. It would include server version and uptime, whether the connection is encrypted and if so the server certificate (the certificate information is already available at the top of the roster). This means creating a new Controller and a new dialog in QtUI.

### Client State Indication
http://xmpp.org/extensions/xep-0352.html defines a method for a client to inform the server that it is inactive (e.g. when a mobile client goes to background) so that the server can take appropriate action (e.g. buffering messages); you could implement this. It'll need the new elements added, parsers and serialisers for them, methods on the CoreClient class to check if the server supports it, and to go inactive and active, and some unit tests.

### Squishing bugs
If you'd rather fix bugs than write new features, we're happy to try to find some for you to look at (although we try to run with 0 known bugs, so we might not have any!).