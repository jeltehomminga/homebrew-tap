# homebrew-tap

The Homebrew formula for [TalkOver](https://github.com/jeltehomminga/talkover), which walks an iOS app in the Simulator with real VoiceOver and writes down what VoiceOver says at every stop, as JSON lines.

```sh
brew trust --formula jeltehomminga/tap/talkover
brew install jeltehomminga/tap/talkover
talkover doctor
```

The first line lets Homebrew 7 install this one formula from a tap outside Homebrew, and nothing else. More on the [docs site](https://jeltehomminga.github.io/talkover/quick-start/).
