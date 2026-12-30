# Findings

Add your own section below. Copy the template, and don't edit other people's sections. Roll conclusions up into the [scorecard summary](../README.md#summary-fill-in-as-evaluations-complete).

## Template: Name, date

- **Machine / OS / Docker version:**
- **Component version / commit / image tag:**
- **Time spent (vs. time box):**
- **Got as far as:** (step number)

| # | Question | Answer |
|---|---|---|
| Q1 | APIs and versions (from `service-info`) | |
| Q2 | Write-back / DRS input: what worked, exact calls | |
| Q3 | Minutes to first successful call; arm64 or emulation | |
| Q4 | Maintained? Last release; contact | |
| Q5 | Recommendation (use / use with caveats / don't use) | |
| | Auth model | |

**Commands and requests that worked** (paste them; they become the compose file and scripts):

```
```

**Where it broke, and how far you got:**

**API gaps filed:** (links)

## Siddhant Rajhans, December 30, 2026

- **Machine / OS / Docker version:** Linux x86_64 cluster node (Rocky Linux 9.3) without Docker: rootless Podman 4.9.4 under the name `docker`, in a private network without internet, images pulled beforehand
- **Component version / commit / image tag:** `quay.io/ohsu-comp-bio/syfon:development`, `sha256:91dbc86cf46e`, built October 7, 2026 (v0.4.5 is from the same day)
- **Time spent (vs. time box):** scripted, so no by-hand time
- **Got as far as:** step 5, all of it, after the three README changes below

| # | Question | Answer |
|---|---|---|
| Q1 | APIs and versions (from `service-info`) | DRS 1.6.0, with `objectRegistrationSupported: true`. 1.6 is still a [draft](https://github.com/ga4gh/data-repository-service-schemas/pull/418): the released DRS 1.5.0 has no `POST /objects/register` and no `POST /upload-request` |
| Q2 | Write-back / DRS input: what worked, exact calls | Works: the request below, then `GET /objects/{id}` and `GET /objects/{id}/access/{access_id}`. The coordinator makes the call after the task completes; from inside the task it would need DRS credentials in the container. `POST /upload-request` answers 400, "upload-request requires explicit upload routing" |
| Q3 | Minutes to first successful call; arm64 or emulation | Answers within a second of starting. The image is published for amd64 and arm64; I ran amd64 |
| Q4 | Maintained? Last release; contact | v0.4.5 on October 7, 2026, the fifth release in a month; no commits since. Contact: GitHub issues |
| Q5 | Recommendation (use / use with caveats / don't use) | Use with caveats: every registration has to name a project, and whoever downloads has to check the bytes, because Syfon stores the checksum and size it is given |
| | Auth model | Local mode uses basic auth for `service-info`, registration and signed URLs. An object's record (name, size, checksum, storage path) can be read without a login. Gen3 mode not tried |

**Commands and requests that worked** (paste them; they become the compose file and scripts):

```
POST /ga4gh/drs/v1/objects/register
{"candidates": [{"name": "weights.txt", "size": 23,
  "checksums": [{"type": "sha256", "checksum": "4f2ca5a983737c464ce672d28b07538d5fc091ac41e8af49cfe012c4f6a16fb6"}],
  "controlled_access": ["/organization/example/project/example"],
  "access_methods": [{"type": "s3", "access_url": {"url": "s3://fl-eval/out/weights.txt"}}]}]}
```

**Where it broke, and how far you got:** as written, steps 4 and 5 stopped at three points, all fixed in the README.

1. `syfon upload` got a 401. The CLI takes its login from `SYFON_USERNAME` and `SYFON_PASSWORD`.
2. Then "no bucket configured for project scope /organization/example/project/example". The bucket entry needs `resources`.
3. Registering got a 400, "project scope is required when object id is not provided". Syfon derives the ID from the checksum and the project, so the request has to name a project in `controlled_access`, an optional field from [a second open draft](https://github.com/ga4gh/data-repository-service-schemas/pull/423).

The three quirks expected in [#18](https://github.com/ga4gh/gif-project-federated-learning/issues/18) are all there: `POST /upload-request` is refused, `mime_type` in a registration is refused (both HTTP 400), and `self_uri` comes back as `drs://<id>` without a hostname.

**Good to know for federated learning:**

- Syfon keeps one object per checksum and project. Registering the same bytes from a second location returned the first object, now with two access methods. A client that takes the first one gets the older copy, or a 404 if that file has been deleted since.
- It doesn't check what it is told: a wrong sha256 and a file that isn't in storage were both accepted. `service-info` says so (`validateChecksums: false`, `validateFileSizes: false`).
- Signed URLs use the configured endpoint. With `localhost:9000` they worked for everything on the same machine; other host names not tried.

**API gaps filed:** none new.
