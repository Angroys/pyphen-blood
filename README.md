# pyphen-blood: a port of the Python library pyphen in Blood

pyphen-blood is an independent port of part of the Python library [pyphen](https://github.com/Kozea/Pyphen) 0.19.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: hyphenation. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Pyphen` with `positions`, `iterate`, `wrap` and `inserted`

**Limits:** Includes the American English patterns. Other dictionaries work from a file, except those that change the spelling at a hyphen, such as Hungarian. The original remembers words, so a repeated word costs it little.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pyphen-blood.git
cd pyphen-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pyphen")
```

## Tests

3 tests in Blood, and 8490 cases with the same result as the original. The port refused 11 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Hyphenate 500 words, seen for the first time | 12.7 | 2.2 | 5.8 times faster |
| The same words again | 0.855 | 1.94 | 2.3 times slower |
| Load the dictionary | 66.7 | 19.9 | 3.4 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pyphen-blood replace the Python library pyphen?

Only for the part it covers: `Pyphen` with `positions`, `iterate`, `wrap` and `inserted`. Includes the American English patterns. Other dictionaries work from a file, except those that change the spelling at a hyphen, such as Hungarian. The original remembers words, so a repeated word costs it little. For input it does not cover it stops with an error. You build it yourself, and importing pyphen still loads the original.

### Is pyphen-blood faster than pyphen?

In the main task (Hyphenate 500 words, seen for the first time) this project measured 12.7 ms for the original and 2.2 ms for the Blood version, which is 5.8 times faster. 1 of the 3 measured tasks was slower.

### Does pyphen-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under GPL-2.0-or-later, LGPL-2.1-or-later or MPL-1.1, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
