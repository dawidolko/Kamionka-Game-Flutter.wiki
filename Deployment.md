# Deployment

The game is a static web build on GitHub Pages at [kamionka.dawidolko.pl](https://kamionka.dawidolko.pl/).

[`ci.yml`](https://github.com/dawidolko/Kamionka-Game-Flutter/blob/main/.github/workflows/ci.yml) runs on every push. It analyses the code, tests the rules and the app, plays two simulated weeks, checks the formatting and builds the web version. A push to `main` that passes is published.

To build it for another host:

```bash
cd app
flutter build web --release --base-href / --no-web-resources-cdn
```

Serve `app/build/web` as static files over HTTPS. The game loads nothing from other servers. Change `--base-href` if it is not at the root of the address.
