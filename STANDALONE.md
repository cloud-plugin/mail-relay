# Standalone build

Core owns installation/catalog metadata, customer connections and BYOK. The SDK revision and release contract are recorded in standalone.json.

Review and commit Cargo.lock and the separate validator lockfile when present. Dispatch the GitHub Actions workflow with publication disabled to run locked checks and tests on a GitHub-hosted Linux runner. Each job uses an isolated Docker Buildx builder. Publication requires a separate job on main and an exact version. The check stage alone enables declared local provider fixture features. Production binaries use default features. Both stages use three Cargo jobs and SDK-revision-scoped caches restricted to trusted Spitzli platform sources.

Core mounts private configuration, issuer keys, mTLS identity, provider credentials and permitted writable storage. Deployment must enforce dropped capabilities, no host network or host socket mounts, no-new-privileges and a read-only root filesystem.

Root native authoring manifests select the validated extension release workflow. Specialized providers and runtimes without a reviewed root manifest select OCI metadata publication only; installation/admission and protocol descriptors remain separate. Test manifests are never promoted. Archives' Core-connected acceptance tests remain in the source monorepo and are listed in standalone.json. UI source is retained separately.
