<p align="center">
  <img width="100%" src="assets/orbit.png" alt="cron. building onchain tools — a late shift at a terminal in orbit.">
</p>

**i’m cron.** i’ve spent 10+ years in software infrastructure. these days i build wallets and automation on solana.

i like turning a routine into one click. the interesting part is what happens if the network drops right after you click.

[**@croncowboy on x**](https://x.com/croncowboy) &nbsp; · &nbsp; [**repositories**](https://github.com/croncowboy?tab=repositories) &nbsp; · &nbsp; [**commits**](https://github.com/croncowboy/likepad/commits/main/)

### currently building

<a href="https://github.com/croncowboy/likepad"><img width="100%" src="assets/likepad.svg" alt="Likepad — Like a post. Launch a coin. Open the Chrome extension repository."></a>

[**likepad**](https://github.com/croncowboy/likepad) turns a manual like on x into a solana token launch. set filters, pick your wallets and start a timed session. the extension handles the rest from your feed.

[**extension tour**](https://github.com/croncowboy/likepad#inside-the-extension) &nbsp; · &nbsp; [**test mode**](https://github.com/croncowboy/likepad#try-it-in-chrome) &nbsp; · &nbsp; [**ledger replay**](https://github.com/croncowboy/likepad/blob/main/docs/testing.md)

<details>
<summary><b>what if the network drops?</b></summary>

i save the transaction signature locally before sending it. if the response disappears, the wallet can check that signature instead of blindly sending a second transfer. [here’s the code](https://github.com/croncowboy/likepad/blob/main/src/transfer.js) and [the test that drops the response](https://github.com/croncowboy/likepad/blob/main/tests/funded-flow.mjs).

</details>

### tools i use

[`solana`](https://github.com/croncowboy/likepad/blob/main/src/launch.js) &nbsp; [`node.js`](https://github.com/croncowboy/likepad/blob/main/build.mjs) &nbsp; [`chrome mv3`](https://github.com/croncowboy/likepad/blob/main/extension/manifest.json) &nbsp; [`three.js`](https://github.com/croncowboy/likepad/blob/main/src/heart.js) &nbsp; [`playwright`](https://github.com/croncowboy/likepad/blob/main/tests/browser.mjs) &nbsp; [`litesvm`](https://github.com/croncowboy/likepad/blob/main/tests/ledger.py)

<a href="https://github.com/croncowboy/likepad/tree/4d14f324348ceb3fca40ea0f7e7bf4e11627ac2d"><img width="100%" src="assets/languages.svg" alt="Likepad v0.3.1 on GitHub by source bytes — JavaScript 68.4%, HTML 15.3%, CSS 13.9%, Python 2.3%"></a>
