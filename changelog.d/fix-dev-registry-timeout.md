### Fixed

- `bun run dev` on Windows no longer stops with a registry permissions error when PowerShell starts
  slowly. The permission check now allows 30 seconds for PowerShell to read the directory access
  list, instead of 5 seconds.
