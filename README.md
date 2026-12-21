# Chainguard Project Theseus feedback
 
This repository is where to report problems with [Chainguard Project
Theseus](https://github.com/chainguard-project-theseus/) and its Guarded Components.
 
## Filing an issue
 
Try a component in a test environment. If something breaks, or behaves
differently from the component it replaces, open an issue here. Please
file one issue per problem.
 
Include:
 
- **The component and its version.**
    - For challoc, the package version,
  plus the feature line from `challoc_features()` or
  `malloc_stats_print` if you can get it.
    - For Thwart, include the Thwart version, Java and Spring or Spring Boot versions, Maven or Gradle, and the engine you migrated from. For migration problems, include what /thwart:thwart reported.
- **Where it ran.** The image or distribution, the architecture and the
  host kernel version.
- **What you did.** A minimal reproduction helps most.
- **What happened,** and how it differs from the expected behavior.

Issues here are public, so don't include credentials, keys, customer
data or anything else you wouldn't post publicly.

To report a security vulnerability, please don't open an issue. Follow
the [security policy](https://github.com/chainguard-project-theseus/.github/blob/main/SECURITY.md)
instead.
 
## Components
 
- [challoc](https://github.com/chainguard-project-theseus/challoc): a
  memory allocator written in Rust, built to replace glibc malloc,
  jemalloc, tcmalloc and mimalloc. Status: experimental.
- [Thwart](https://github.com/chainguard-project-theseus/Thwart):  a server-side template engine for Spring web apps, built to replace runtime template engines like Thymeleaf, JSP and FreeMarker. Status: experimental.
- [cg-pcre2](https://github.com/chainguard-project-theseus/cg-pcre2): a
  memory safe reimplementation of [PCRE2](https://github.com/PCRE2Project/pcre2), built for Wolfi. Status: experimental.
- [cg-libpng](https://github.com/chainguard-project-theseus/cg-libpng): a
  memory safe reimplementation of [libpng](http://www.libpng.org/pub/png/libpng.html), built for Wolfi. Status: experimental.


## Pull requests
 
We aren't accepting pull requests.
 
## Trademarks
 
Use of the Chainguard and challoc names, as well as other Chainguard trademarks, logos, and brand assets, is governed by the Chainguard Trademark Use Policy located at: https://www.chainguard.dev/legal/chainguard-trademark-use-policy.
