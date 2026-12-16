### 0.2.1


* Dependency resolution is now a no-op unless `LINK_PHASE` is set, so a parallel multi-phase craft no longer aborts configure with a "library was not found" error for a dependency that does not exist yet
* Header-only (INTERFACE) libraries now clear `LIBRARY_COMPILE_TARGET` and `LIBRARY_LINK_TARGET,` so callers detect them and skip target personalization instead of failing on an empty target, and no stale target leaks from a previous library

## 0.2.0


* Dependency resolution is now a no-op unless `LINK_PHASE` is set, so a parallel multi-phase craft no longer aborts configure with a "library was not found" error for a dependency that does not exist yet
* Header-only (INTERFACE) libraries now clear `LIBRARY_COMPILE_TARGET` and `LIBRARY_LINK_TARGET,` so callers detect them and skip target personalization instead of failing on an empty target, and no stale target leaks from a previous library


### 0.1.2






* integration docs now centered on the mulle-core umbrella library
* added cmake, mulle-sde, and clib embedding instructions
* removed legacy quickstart and manual cmake install sections



* source files now carry BSD 3-clause license headers
* API documentation table of contents moved to asset/dox/api/toc/

### 0.1.1

Various small improvements
