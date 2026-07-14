# HPM SDK Versioning

The official HPM SDK is tracked as a submodule:

```text
third_party/hpm_sdk -> https://github.com/hpmicro/hpm_sdk.git
```

## Why Use A Submodule

- Keep this FAE repository small.
- Pin every debug session to an exact SDK commit.
- Avoid copying the complete SDK source history into this repository.
- Allow SDK updates to be reviewed as explicit submodule pointer changes.

## Initialize SDK Locally

```bash
git submodule update --init --depth 1 third_party/hpm_sdk
```

## Record A Case

When creating a case note, record:

- HPM SDK commit:
- Chip:
- Board:
- Toolchain:
- Debugger:
- Reproduction steps:

Get the SDK commit:

```bash
git -C third_party/hpm_sdk rev-parse HEAD
```

## Update SDK Pointer

```bash
git -C third_party/hpm_sdk fetch origin main
git -C third_party/hpm_sdk checkout origin/main
git add third_party/hpm_sdk
git commit -m "Update HPM SDK submodule"
```

For customer-specific SDK patches, keep them in a fork or a dedicated branch and record the branch name in the case note.
