---
layout: home
title: "Wickra Verify — confirm or refute a claimed backtest report"
titleTemplate: false

hero:
  name: "Wickra Verify "
  text: "Confirmed, or refuted."
  tagline: "Hand over a (strategy, data, claimed report) triple and get a deterministic verdict — confirmed or refuted — that anyone can recompute in ten languages."
  image:
    src: /wickra-mark.svg
    alt: "Wickra Verify"
    width: 320
    height: 320
  actions:
    - theme: brand
      text: View on GitHub
      link: https://github.com/wickra-lib/wickra-verify
    - theme: alt
      text: How it works
      link: /about

features:
  - icon: ⚖️
    title: "A verdict, not an opinion"
    details: "Give it the strategy, the data and the report someone claims they got. It recomputes and answers: confirmed, or refuted — and where the two differ."
  - icon: 🌍
    title: "Recomputable anywhere"
    details: "The same triple gives the same verdict in Rust, Python, Node, WASM, C, C++, C#, Go, Java and R, because the comparison is over a canonical form rather than a rendering."
  - icon: 🔍
    title: "Two independent checks"
    details: "A report can match while its hash does not, and the other way round. Both are reported separately, so a mis-blessed claim is visible rather than masked."
  - icon: ⚙️
    title: "Built on the core"
    details: "The same deterministic engine and the same 495 indicators as the rest of the stack, so a verdict is not a second opinion from a second implementation."
---

<script setup>
const installTabs = [
  { label: 'Python', lang: 'bash', code: 'pip install wickra-verify' },
  { label: 'Node', lang: 'bash', code: 'npm install wickra-verify' },
  { label: 'Rust', lang: 'bash', code: 'cargo add wickra-verify-core' },
  { label: 'WASM', lang: 'bash', code: 'npm install wickra-verify-wasm' },
  { label: 'C', lang: 'bash', code: '# prebuilt header + library from GitHub releases:\n# github.com/wickra-lib/wickra-verify/releases' },
  { label: 'C#', lang: 'bash', code: 'dotnet add package Wickra.Verify' },
  { label: 'Go', lang: 'bash', code: 'go get github.com/wickra-lib/wickra-verify-go' },
  { label: 'Java', lang: 'xml', code: '<!-- Maven Central -->\n<dependency>\n  <groupId>org.wickra</groupId>\n  <artifactId>wickra-verify</artifactId>\n  <version>0.2.3</version>\n</dependency>' },
  { label: 'R', lang: 'r', code: 'install.packages("wickraverify", repos = "https://wickra-lib.r-universe.dev")' },
]
</script>

## Install

You do not need the language the claim was made in: a report from an R script can be
checked from Node.js, one from Go in the browser.

<InstallTabs :tabs="installTabs" />

A claim checked in each language: [API pages](/api/rust).

## Built on the Wickra core

The recomputation is a plain [`wickra-backtest`](https://github.com/wickra-lib/wickra-backtest)
run over the data you were given; `verify` then compares the claimed report with it field by
field, and `explain` puts the differences into words. A claim pinned as a hash instead of a
report belongs to [Wickra Proof](https://proof.wickra.org).

> Confirmed means the numbers follow from the inputs, not that the inputs were fair.
> The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.
