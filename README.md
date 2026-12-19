# Hello Bazel

Build two tiny targets on a Namespace Linux runner. The first writes a greeting. The second checks the exact text and produces bazel-bin/result.txt.

## Run it

Open Actions → Bazel greeting, choose Run workflow on main, then pick a mode.

- runner runs Bazel with the runner's normal configuration.
- cache configures the Namespace remote cache and keeps execution on the runner.
- remote requests Namespace remote execution. Repeated builds may use cached outputs.

In the build log, look for the process summary and Hello from Bazel. A remote cache hit is different from a remote execution. The workflow downloads the result for the final check.

Locally, use Bazel 7.6.1 and run

    bazel build //:check
    cat bazel-bin/result.txt
