# Reproduction
Run: `pnpm mastra build`

# Observed error
```
INFO [2025-10-03 14:20:21.147 +0100] (Mastra CLI): Analyzing dependencies...
INFO [2025-10-03 14:20:21.934 +0100] (Mastra CLI): Optimizing dependencies...
INFO [2025-10-03 14:20:26.922 +0100] (Mastra CLI): Bundling Mastra application
ERROR [2025-10-03 14:20:27.279 +0100] (Mastra CLI): Mastra Build failed
    error: {
      "message": "Failed during bundler bundle stage: Expected ';', '}' or <eof> in /Users/cian/Code/mastra-dd-trace-repro/node_modules/dd-trace/package.json",
      "details": {
        "message": "Failed during bundler bundle stage: Expected ';', '}' or <eof> in /Users/cian/Code/mastra-dd-trace-repro/node_modules/dd-trace/package.json",
        "domain": "DEPLOYER",
        "category": "SYSTEM",
        "details": {}
      },
      "code": "DEPLOYER_BUNDLER_BUNDLE_STAGE_FAILED"
    }
```

# Root cause
Dependency on `"lodash.sortby"` in `node_modules/dd-trace/package.json`.
(Any dependency with a `.` in it will cause this error.)
