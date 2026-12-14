@Library('jenkins-library') _

// Build, test and publish to GHCR only. Deployment goes through a gitops pull request.
nodeContainerRelease(
  sharedConfigFileId: 'ute-demo-nodejs-cicd-config',
  imageName: 'under-tree-e/ute-demo-nodejs',
  registry: 'ghcr.io',
  registryCredentialsId: 'ghcr-under-tree-e-publish',
  publishOnly: true,
  testPort: '3101',
  smokeTestEnv: [
    SESSION_SECRET: 'ci-smoke-session-secret',
    SESSION_COOKIE_SECURE: 'false',
  ],
)
