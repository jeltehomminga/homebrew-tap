# homebrew-tap

The Homebrew formula for [TalkOver](https://github.com/jeltehomminga/talkover), which walks your app with a real screen reader, VoiceOver in the iOS Simulator or TalkBack on an Android emulator, and writes down what it says at every stop, as JSON lines.

```sh
brew trust --formula jeltehomminga/tap/talkover
brew install jeltehomminga/tap/talkover
talkover doctor
```

The first line lets Homebrew 7 install this one formula from a tap outside Homebrew, and nothing else. The last one checks your Mac for iOS; for Android it is `talkover doctor --android`. More on the [docs site](https://jeltehomminga.github.io/talkover/quick-start/).
