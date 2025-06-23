## Pufferfork is a software that first began development in january 2025

Originally it was a project that aimed to be pr'd in the future to its upstream (Pufferfish), however it having been declined by kevin multiple times because of the fact he wanted to do the update by himself and as of now (23.06) he still hasn't done it this project grew to be a continuation of Pufferfish's legacy along with some other projects.

***This project is not developed/endorsed by Pufferfish Host. This is a community-driven unofficial continuation of Pufferfish***

Currently this project while building on top of the pufferfish original code, is removing a lot of its technical debt and improving it based on the newest practices and changes while still striving to be in line with the original pufferfish.

### Some of the notable changes to the project:

> [!TIP]
> Related to the software itself:

**-> Reworked pufferfish commands to be brigadier based**

**-> Fixed some of the long standing bugs in pufferfish such as:**
   - The head rotation bug
   - Flare not grabbing all config files
   - Useless allocations
   - Spark leaking flare and sentry tokens (credits go to @Biquaternions)

**-> Improved the SIMD implementation by a bit**

**-> An updated flare implementation by @Serlith-Network which supports more architectures and operating systems**

**-> Updated sentry and more contexts (credits to @GroobleDierne)**

**-> Updated DAB implementation inspired by a PR to Paper which includes more entities**

### Other notable changes/additions, however less related to the software include:

-> Implemented tests ensuring SIMD's functionality stays in tact

-> Created a benchmarking software for SIMD which aims to also lessen the maintenance burden **and** allows people to benchmark one of pufferfish's most known features


## Support policy
> [!IMPORTANT]
> It's recommended you read all of this before asking for support

A: So how does Pufferfork manage older/newer versions?

-> Our support policy is the following:

**We will:**

- Publish beta builds for pre-release versions when possible

- Support offline mode

- Have a PR open on this repo for every update

- Try to respond to issues and address them 

- Accept meaningful pull requests

**We won't:**

- Support older versions after the experimental phase for a newer one ends (even then updates might be rare/nonexistent)

- Accept "shady" code
