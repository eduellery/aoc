# Advent of Code

My Advent of Code journey so far...

## Where are the submodules?

*2026-12-06*: Git 3.0 is planned to default to SHA-256 for new repositories. Why? It is an [old story by now, the SHAttered attack](https://security.googleblog.com/2017/02/announcing-first-sha1-collision.html)... For now (2.x), Git still defaults to SHA-1. In preparation, [GitHub changed new repository creation to SHA-256](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/), unless specified otherwise.

Inadvertently, I created the repository for [AoC 2026](https://github.com/eduellery/aoc-2026) as a SHA-256 one. Trying to add it as a submodule here failed due to the lack of interoperability between different hash algorithms. I had two choices:

1. Keep `aoc` on SHA-1, dooming all future repositories to SHA-1. I would also need to recreate `aoc-2026`, but that is a minor concern as it is brand new and has little history.
2. Convert `aoc` to SHA-256 via fast-export/fast-import. But that would also mean converting all 11 repositories from 2015 to 2025, which I'm not willing to do.

Overall, I have a gut feeling that breaking submodule interoperability between hash algorithms is a bad decision, but I suppose there are strong reasons for it that I'm simply unaware of.

## My repos

| Year                                  | Repository                                                  | Language   | Finished? |
|---------------------------------------| ----------------------------------------------------------- | ---------- |-----------|
| [2015](https://adventofcode.com/2015) | [eduellery/aoc-2015](https://github.com/eduellery/aoc-2015) | Python     | Yes       |
| [2016](https://adventofcode.com/2016) | [eduellery/aoc-2016](https://github.com/eduellery/aoc-2016) | Python     | Yes       |
| [2017](https://adventofcode.com/2017) | [eduellery/aoc-2017](https://github.com/eduellery/aoc-2017) | Java 17    | Yes       |
| [2018](https://adventofcode.com/2018) | [eduellery/aoc-2018](https://github.com/eduellery/aoc-2018) | C++        | No (32)   |
| [2019](https://adventofcode.com/2019) | [eduellery/aoc-2019](https://github.com/eduellery/aoc-2019) | C          | No (10)   |
| [2020](https://adventofcode.com/2020) | [eduellery/aoc-2020](https://github.com/eduellery/aoc-2020) | Julia      | Yes*      |
| [2021](https://adventofcode.com/2021) | [eduellery/aoc-2021](https://github.com/eduellery/aoc-2021) | Kotlin     | Yes*      |
| [2022](https://adventofcode.com/2022) | [eduellery/aoc-2022](https://github.com/eduellery/aoc-2022) | Typescript | No (08)   |
| [2023](https://adventofcode.com/2023) | [eduellery/aoc-2023](https://github.com/eduellery/aoc-2023) | Swift      | No (06)   |
| [2024](https://adventofcode.com/2024) | [eduellery/aoc-2024](https://github.com/eduellery/aoc-2024) | Go         | No (22)   |
| [2025](https://adventofcode.com/2025) | [eduellery/aoc-2025](https://github.com/eduellery/aoc-2025) | Java 25    | No (06)   |
| [2026](https://adventofcode.com/2026) | [eduellery/aoc-2026](https://github.com/eduellery/aoc-2026) | Lua        | Ongoing   |

* to be refactored

- [ ] Finish 2026 - 25%
- [ ] Finish 2025 - 50%
- [ ] Refactor Julia (2020)
- [ ] Refactor Kotlin (2021)
- [ ] Finish 2018 - 64%
- [ ] Finish 2019 - 20%
- [ ] Finish 2022 - 16%
- [ ] Finish 2023 - 12%
- [ ] Finish 2024 - 44%

## Languages I want to try out

- Zig (2027)
- Pascal (2028) - 30 years since I learned it as my first programming language (CS101)
- 2029 is open...
- Rust (2030) - The year I finally do it in Rust (besides everybody codes)
- Labview (2031) - 30 years since I used it for the first time in my first official job

## Languages I'm not sure I want to try out

- Elixir
- OCaml

## My stars

⭐ Total stars: 346 (of 548) - 63%

You can find my stars [here](STARS.md)
