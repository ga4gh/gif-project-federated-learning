# Findings

Add your own section below. Copy the template, and don't edit other people's sections.

## Template: Name, date

- **Stack tested:** (TES implementation + DRS implementation + storage, with versions)
- **Machine / OS / Docker version:**
- **Time spent:**

| Step | Result (pass / pass with glue / fail) | Variant | Notes |
|---|---|---|---|
| A1 bring up | | | |
| A2 register input | | | |
| A3 register weights | | | |
| A4 submit task | | a / b | |
| A5 task reads and writes | | | |
| A6 register output | | a / b | |
| A7 resolve and verify | | | |
| A8 real training step (stretch) | | | |

**Glue we had to write** (each one is a candidate API gap):

1.

**Wall time A2–A7, and how much was overhead:**

**What a Driver Project would need to configure:**

**API gaps filed:** (links)

## Siddhant Rajhans, December 30, 2026

- **Stack tested:** Funnel 0.12.3 (TES 1.1.0), Syfon `development` image `sha256:91dbc86cf46e` (advertises DRS 1.6.0), MinIO RELEASE.2026-12-21T00-09-29Z from Chainguard
- **Machine / OS / Docker version:** Linux x86_64 cluster node (Rocky Linux 9.3) without Docker: rootless Podman 4.9.4 under the name `docker`, in a private network without internet, images pulled beforehand. The compose services ran as `docker run` commands with the same images, commands and config files, on the host network, MinIO as root
- **Time spent:** scripted, so no by-hand time. The stack answers 6 seconds after the start command, and a full run takes 9 seconds

| Step | Result (pass / pass with glue / fail) | Variant | Notes |
|---|---|---|---|
| A1 bring up | pass | | 6 s with the images already pulled |
| A2 register input | pass with glue | | Only with a project in the request |
| A3 register weights | pass with glue | | Same |
| A4 submit task | fail | a | `SYSTEM_ERROR`, "could not find matching storage system for: drs://..." |
| A4 submit task | pass with glue | b | Both objects resolved to signed URLs first |
| A5 task reads and writes | pass | | The output log has `path`, `size_bytes` and `url`, no checksum |
| A6 register output | not tried | a | |
| A6 register output | pass with glue | b | |
| A7 resolve and verify | pass | | |
| A8 real training step (stretch) | pass | | Loss 0.728 to 0.552, accuracy 0.503 to 0.742, on the 600 toy rows |

**Glue we had to write** (each one is a candidate API gap): the seven items at the end of the script's output below. Six were already foreseen in the script; the project in registrations is new.

**What had to change in the kit:**

- Registration. As shipped, the run stopped at A2 with HTTP 400. The script now names a project if the server refuses the plain request.
- A7 could pass without reading the new file. Syfon keeps one object per checksum and project, with an access method for each copy, and A7 took the first one. In `--hello` mode that is the input weights, and in a second full run it is the first run's output. When I overwrote the new output with zeros right after registering it, A7 still passed. It now asks for the copy this run wrote, and fails in that case.

**Wall time A2–A7, and how much was overhead:** 4 s, or 6 s with variant a. The task took 3.5 to 3.8 s of that: about 3.1 s for Funnel's attempt to pull the local-only `fl-train:dev` image, 0.3 to 0.6 s for the container, and 0.01 s of actual training inside it. Registering and resolving took about 10 ms per step.

**What a Driver Project would need to configure:**

- One storage address that works for Syfon, Funnel and the coordinator, and the same bucket credentials in both config files.
- A project name for registrations (`DRS_PROJECT` for this script).
- A login for Funnel. With this config anyone who reaches port 8000 can run and read tasks.
- Who may read task records (`TaskAccess` in Funnel's config, `All` by default). The signed input URLs are in `inputs[].url` and again in the system logs. I listed the tasks without a login and downloaded the site's partition from the URL in the record, which works until the URL expires (an hour here).

**API gaps filed:** none new. This run confirms [#27](https://github.com/ga4gh/gif-project-federated-learning/issues/27) (`drs://` inputs), [#28](https://github.com/ga4gh/gif-project-federated-learning/issues/28) (no checksums in output logs) and [#29](https://github.com/ga4gh/gif-project-federated-learning/issues/29) (nothing registers outputs).

<details>
<summary>Output of the script, second of three runs on the same node</summary>

**Round-trip run `20261230-183554`**

- **DRS:** http://localhost:8080
- **TES:** http://localhost:8000
- **image:** fl-train:dev
- **DRS service-info:** drs 1.6.0, objectRegistrationSupported=True, uploadRequestSupported=None
- **TES service-info:** tes 1.1.0

| Step | Result | Variant | Seconds | Notes |
|---|---|---|---|---|
| A1 bring up node | MANUAL |  |  | Timed by hand; record minutes from clean clone in FINDINGS.md |
| A2 register input partition | GLUE |  | 0.01 | DRS /upload-request not usable (HTTP 400); wrote to storage directly<br>refused without a project (HTTP 400); registered with controlled_access [/organization/fl-eval/project/roundtrip]<br>server returned self_uri 'drs://2a1ac62b-f8c4-5bd5-8f09-50e59cf5e318' without a hostname; built drs://localhost:8080/2a1ac62b-f8c4-5bd5-8f09-50e59cf5e318 instead<br>drs://localhost:8080/2a1ac62b-f8c4-5bd5-8f09-50e59cf5e318  (27515 bytes) |
| A3 register global weights | GLUE |  | 0.01 | DRS /upload-request not usable (HTTP 400); wrote to storage directly<br>refused without a project (HTTP 400); registered with controlled_access [/organization/fl-eval/project/roundtrip]<br>server returned self_uri 'drs://f4082fec-c409-530c-9638-690742bd2bcc' without a hostname; built drs://localhost:8080/f4082fec-c409-530c-9638-690742bd2bcc instead<br>drs://localhost:8080/f4082fec-c409-530c-9638-690742bd2bcc  (1870 bytes) |
| A4 submit task with drs:// inputs | FAIL | a | 2.01 | task c1d0d8dc-04a9-11f2-9042-46dcf77702ba ended SYSTEM_ERROR<br>level='info' msg='Version' timestamp='2026-12-30T18:35:54.960482662-05:00' task_attempt='0' executor_index='0' GitUpstream='https://github.com/calypr/funnel' BuildDate='2026-11-09T21:24:02Z' Version='0.12.3' GitCommit='738ab75a' GitBranch='v0.12.3'<br>level='error' msg='System error' timestamp='2026-12-30T18:35:54.963154668-05:00' task_attempt='0' executor_index='0' error='Input download not supported by storage: could not find matching storage system for: drs://localhost:8080/2a1ac62b-f8c4-5bd5-8f09-50e59cf5e318<br>' |
| A4 submit task with resolved access URLs | GLUE | b | 0.01 | resolved both objects to signed URLs via DRS access endpoints<br>task c3048069-04a9-11f2-9042-46dcf77702ba |
| A5 task reads inputs, writes outputs | PASS |  | 4.0 | task c3048069-04a9-11f2-9042-46dcf77702ba COMPLETE<br>TES output logs: 2 entries, fields: ['path', 'size_bytes', 'url'] |
| A6 task registers its own output | SKIP | a |  | Not automated: needs DRS and storage credentials inside the task container, and TES has no standard way to pass secrets. Try by hand if time allows. |
| A6 coordinator registers output | GLUE | b | 0.01 | read sha256/size from task sidecar in storage, then POST /objects/register<br>drs://localhost:8080/708da486-cfb2-5acf-a757-1b0f5cfb8f9d |
| A7 resolve new DRS object and verify | PASS |  | 0.01 | downloaded 1870 bytes; sha256 matches |
| A8 real training step | PASS |  |  | n_examples=600, loss 0.7282 -> 0.5521, acc 0.503 -> 0.742 |

**Glue we had to write (candidate API gaps):**

1. Getting bytes into storage: the DRS /upload-request path was not usable with this implementation, so inputs were written with an S3 client and then registered.
2. Registration needs a project: the server refused the request (HTTP 400) until controlled_access named an organization and project in the server's own path format. That field is optional in the DRS draft that adds it (schemas pull request 423).
3. DRS URIs: the server's self_uri has no hostname (drs://<id>), so the test built hostname-based URIs (drs://<host>/<id>) itself.
4. TES inputs and DRS: the TES implementation could not take drs:// URIs as task inputs, so the coordinator resolved each object to a signed URL first. TES does not say how DRS URIs in inputs should be handled.
5. Signed-URL lifetime: URLs resolved at submission must outlive queueing and staging; nothing in TES or DRS coordinates that.
6. Output checksums: TES output logs don't carry checksums, and DRS registration requires one, so the task wrote a sidecar metrics.json with the sha256 and the coordinator read it from storage.
7. Linking TES outputs to DRS: nothing connects a TES output URL to a DRS object; the coordinator had to register it after the task finished.

</details>
