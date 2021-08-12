

Well, because Blender only supports integers in the version tuple and
no strings.

Yet we want alpha, beta and RC releases and somehow encode this in the
version number.

Also, we want to include the platform and build numbers for addons that
are not pure python. 

Normally, and with semver, you would have a version numbers like e.g.
1.0.0-STABLE, 1.0.0-STABLE+1234, 1.0.0-ALPHA1-1234 or 1.0.0-RC1+1234.

So additional fields have been added to the semver based 3 tuple that make
up a standard version number.

A version number conveys the following information

```
<release>.<feature>.<patch>.<state>.<increment>.<blender-release>.<blender-feature>.<blender-patch>.<build-number>
```

- release
 
  The (major) release number.

- feature

  The (minor) feature number.

- patch

  The patch number.

- state

  The state number

  - 1 depicts a release in alpha state, or alpha for short
  - 2 depicts a release in beta state, or beta for short
  - 3 depicts a release in release candidate state, or RC for short
  - 4 depicts a stable release

- increment

  The state increment number

  - 0 is always the stable release increment
  - 1..N the non stable release state increment

- build number

  The build number.


### Example Version Numbers

- 1.0.0

  a stable release

- 1.0.0.1.2

  the second alpha (1) release increment (2) for future stable release 1.0.0

- 1.0.0.2.5

  the fifth beta (2) release increment (5) for future stable release 1.0.0

- 1.0.0.3.1

  the first release candidate (3) release increment (1) for future stable release 1.0.0

- 1.0.0.1234

  stable release with build number

