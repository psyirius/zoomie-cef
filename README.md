# zoomie-cef

**Experimental.** Our own builds of the [Chromium Embedded Framework](https://github.com/chromiumembedded/cef), made from source on GitHub's own runners. Nothing depends on them yet.

They have the codecs that [CEF's official builds](https://cef-builds.spotifycdn.com/index.html) leave out on purpose ([cef#3559](https://github.com/chromiumembedded/cef/issues/3559)): H.264, AAC and HEVC. Without them, a page can't play most of the video on the web.

This is also where our own changes to CEF will go, such as fixes and improvements from [Electron](https://github.com/electron/electron/tree/main/patches). There are none so far: what is built is CEF as it is, with other build settings.

The scripts and workflows come from [anomalyco/cef-builds](https://github.com/anomalyco/cef-builds) (MIT). See [Where this comes from](#where-this-comes-from).

## What is built

The version in [`CEF_VERSION`](CEF_VERSION), for the platforms in [`platforms.json`](platforms.json), as "minimal" distributions with the official file names.

| Platform | Runner | Time from scratch | Jobs |
| --- | --- | --- | --- |
| `linux64` | `ubuntu-24.04` | 7.8 h | 2 |
| `linuxarm64` | `ubuntu-24.04`, cross-compiled | 14.0 h | 3 |
| `windows64` | `windows-2025` | 12.3 h | 3 |
| `windowsarm64` | `windows-2025`, cross-compiled | 17.2 h | 4 |
| `macosarm64` | `xcode-27` | 15.0 h | 3 |
| `macosx64` | `xcode-27`, cross-compiled | 19.6 h | 4 |

The times are those of [anomalyco's build of 158.0.7](https://github.com/anomalyco/cef-builds/actions/runs/48451209147) on 10 December 2026. The platforms build side by side, so all six take about 20 hours. A later version of the same CEF branch starts from the objects of the last build and is quicker.

## Running a build

In **Actions**, run **Build CEF**, or:

```sh
gh workflow run build.yml -R psyirius/zoomie-cef -f platforms=linux64
gh workflow run build.yml -R psyirius/zoomie-cef -f platforms=macosarm64,macosx64,linux64,linuxarm64,windows64,windowsarm64
```

| Input | What it does |
| --- | --- |
| `platforms` | The platforms to build, separated by commas |
| `cef_version` | Another version than the one in `CEF_VERSION`, as in the official file names |
| `gn_defines` | GN args to add; they win over the others |
| `pgo` | Off: build without Chromium's PGO profiles |
| `variables` | Variables of the platforms' scripts, such as `XCODE_VERSION=27.1` |
| `resume_run`, `resume_part` | Carry on from the tree that a failed run left: its run id, and the number at the end of its artifact `cef-state-<platform>-<part>` |
| `clean` | Build everything, without the last build's objects |

A job may run for six hours, and a build takes longer. So each platform is a chain of jobs: a job builds for five hours, then hands the whole tree to the next one as an artifact. The job that finishes checks that FFmpeg's H.264 and AAC decoders were compiled, and makes the distribution. When a job fails, *Re-run failed jobs* carries on from the tree of the job before it. Trees are kept for 7 days.

## Releases

A run puts what it built in a **draft** release, named after the CEF version. For each platform it has the archive, its SHA-256 and the `args.gn` it was built with.

Only people who can write to this repository see a draft. To publish it:

```sh
gh release edit '<version>' -R psyirius/zoomie-cef --draft=false --prerelease
```

- Publishing gives builds with patented codecs to anyone. Read [Licences and patents](#licences-and-patents) first.
- A run's artifacts are public already: anyone signed in to GitHub can download them, the distributions for 30 days, even while the release is a draft.
- The files of a published release are never replaced. A run can only add platforms that it lacks.

## Moving to another version

Run **Watch CEF**. It looks for a newer version on the same CEF branch, writes it in `CEF_VERSION` and builds it for every platform. With `dry_run` it only says whether there is one. It has no schedule.

For another branch, write the version in `CEF_VERSION` by hand, and check these against [CEF's table of branches](https://chromiumembedded.github.io/cef/branches_and_building):

- `XCODE_VERSION` in [`scripts/lib/macos.sh`](scripts/lib/macos.sh);
- the Windows SDK in [`scripts/lib/windows.sh`](scripts/lib/windows.sh);
- `CODEC_SOURCES` in [`scripts/cef-build.sh`](scripts/cef-build.sh).

The first job stops within the hour when one of them is wrong.

## When we change CEF itself

CEF keeps its own patches to Chromium in its `patch` folder, and applies them in the `fetch` step of [`scripts/cef-build.sh`](scripts/cef-build.sh). Ours belong in the same step. Two things to settle then:

- **The name.** The archive's name is computed from CEF's commit, so a build with our changes would have the same name as the official one. It needs its own.
- **The credit.** Electron's code is MIT: its copyright notice goes with whatever we take.

## GitHub's limits

For a public repository and GitHub's standard runners, checked on 22 December 2026 ([limits](https://docs.github.com/en/actions/reference/limits), [billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)):

| What | Limit |
| --- | --- |
| Minutes | Free, with no monthly limit. Larger runners are billed, even here |
| One job | 6 hours |
| One run | 35 days |
| Jobs at once | 20, of which 5 on macOS (GitHub Free) |
| Cache | 10 GB for the repository. The builds don't use it |
| Artifacts | See below |

GitHub's pages give GitHub Free 500 MB of artifacts and don't say whether public repositories count. In practice they seem not to: other public repositories, on personal accounts too, keep several GB of them for more than a week. A build needs that: the tree handed from job to job is about 12 GB, and the objects kept for the next build are 1 to 3 GB for each platform, for 90 days.

## Where this comes from

The first commit has the files of [anomalyco/cef-builds](https://github.com/anomalyco/cef-builds) at `86a7f32`, unchanged. That repository continues the work of [KodeinKoders/BoCEFwPC](https://github.com/KodeinKoders/BoCEFwPC), [qinuoyun/bottreas-cef](https://github.com/qinuoyun/bottreas-cef) and [dpfaffenbauer/OpenArch](https://github.com/dpfaffenbauer/OpenArch). What we changed:

- the actions are pinned by commit hash, not by tag, and the repository's settings refuse any other;
- CEF's checkout tool comes from the commit that is built, not from its branch;
- releases start as drafts, and published files are never replaced.

## Licences and patents

The scripts and workflows are under the [MIT licence](LICENSE). What they build is not: CEF and Chromium are under BSD licences, and each distribution has its `LICENSE.txt` and `CREDITS.html`. Chromium's FFmpeg is under the LGPL; its source is Chromium's, at the version in the archive's name, built with the `args.gn` in the release.

H.264, AAC and HEVC are covered by patents in many countries. Whoever distributes these builds, or a program that contains them, is responsible for the licences that apply.
