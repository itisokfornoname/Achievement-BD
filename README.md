# BallsDex Achievements Package

Achievement package for BallsDex version 3. Version has been fixed by kot. Kot is not the creator of this package; all creative rights go to the original creators of this package, and no credit should be given towards itisokfornoname.


## Installation

Add the following into your `config/extra.toml` file. If one does not exist, create one.

```toml
[[ballsdex.packages]]
location = "git+https://github.com/itisokfornoname/Achievement-BD"
path = "achievements"
enabled = true
```

### Example of Multiple Packages:
```
[[ballsdex.packages]]
location = "https://example.com"
path = "path name"
enabled = true

[[ballsdex.packages]]
location = "https://example.com"
path = "path name"
enabled = true
```
