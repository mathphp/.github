<p align="center">
  <img src="https://raw.githubusercontent.com/mathphp/.github/main/profile/assets/mathphp-banner.png" alt="MathPHP — Mathematics for PHP, made predictable." width="100%">
</p>

MathPHP brings readable mathematical expressions to PHP applications. The open-source core is a dependency-free scalar expression evaluator with explicit grammar, useful errors, and configurable resource limits. It parses expressions into an immutable syntax tree and never uses PHP `eval()`.

### Get started

```sh
composer config repositories.mathphp vcs https://github.com/mathphp/mathphp.git
composer require mathphp/mathphp:^0.3
```

```php
use MathPHP\Math;

Math::evaluate('2 + 3 * 4');              // 14
Math::evaluate('sqrt(81) + 3!');          // 15.0
Math::evaluate('2x + 1', ['x' => 4]);     // 9
```

The core supports PHP 8.2 and later and is released under the MIT license.

### Explore the project

| Repository | What you'll find |
| --- | --- |
| [MathPHP](https://github.com/mathphp/mathphp) | The public core library, installation instructions, examples, and tests. |
| [Documentation](https://github.com/mathphp/mathphp-docs) | Guides for expressions, functions, variables, errors, resource limits, and integration. |
| [Specifications](https://github.com/mathphp/mathphp-specs) | Language contracts and implementation traceability. |
| [Website](https://github.com/mathphp/mathphp-website) | The companion website and interactive evaluator. |

Try the [website and playground](https://mathphp.diderichsen.com), or start with the [getting-started guide](https://github.com/mathphp/mathphp-docs/blob/main/getting-started.md).

### Optional add-ons

For applications that need more than scalar evaluation, MathPHP offers separately distributed private packages:

- **Explaining** — step-by-step explanations and translations.
- **Visuals** — renderer-neutral visual models, plots, and SVG output.
- **Units** — unit-aware expressions and dimensional quantities.

Learn about access through [GitHub Sponsors](https://github.com/sponsors/mathphp).

### Contribute

Bug reports, focused pull requests, and documentation improvements are welcome. Please open issues in the relevant repository and include a small reproducible example when reporting unexpected behavior.

[![advertisement](https://ads.servead.net/i/32c2600a-de8a-43d1-80b9-067ab734dc79.svg)](https://ads.servead.net/c/32c2600a-de8a-43d1-80b9-067ab734dc79)
