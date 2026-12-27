# Multiplayer Trivia Game
[Play it here!](https://lauraschultz.github.io/trivia)
#### Future enhancements/features:
- [ ] Think of a better name 🤓
- [ ] Deep link to game (so that link can be shared with friends)
- [ ] Calculate time to answer each question based on length of text, maybe let game creator choose slow-med-fast game speed also?
- [ ] Play again button at end of game 
- [ ] When answer is revealed, show icons next to players' names based on who answered correctly/incorrectly 

#### Bug fixes:
- [ ] On mobile, scroll position should return to top when a new page is shown

When app is closed:
- [ ] number of players joining should be decremented
- [ ] if player is game creator, what should happen?
# react-socket-quiz-multiplayer
# react-socket-quiz-multiplayer


## Backend

From `backend/`, run `npm ci` and `npm start`. Production uses Node directly and supports `npm ci --omit=dev`. Use `npm run dev` for automatic restarts. The CI syntax checks do not connect to the external quiz service.
