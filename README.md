# Hi there, I'm Prasanna Dabi 👋 


### 🛡️ Cybersecurity Practitioner | Cloud Security Architect
Specializing in cloud infrastructure hardening and advanced threat detection.


<img src="https://gitranks.com/api/badge/v2/prasanna8585?ranking=c&context=global&type=percentile&meta=none&label=Contributor+Rank&cornerStyle=rounded&labelBgColor=%235c5c5c&valueBgColor=%237c3aed" /> [![prasanna8585 on GitRanks: gitranks Elite](https://gitranks.com/badge/user/prasanna8585/tier.svg?by=contributions&scheme=tier&logo=0)](https://gitranks.com/profile/prasanna8585)

---

### 🏆 Featured Security Discovery: CVE-2026-96804
* **Project:** MLflow (`mlflow/mlflow`)
* **Vulnerability:** Unconditional Deserialization Safety Switch Bypass / Remote Code Execution - CVSS 8.8
* **Official Advisory:** [CVE-2026-96804](https://nvd.nist.gov/vuln/detail/CVE-2026-96804) | [VU#369093](https://kb.cert.org/vuls/id/369093)
* **Impact:** Discovered an un-guarded deserialization flaw in MLflow's `statsmodels` model flavor, which called `pickle.load()` directly without ever consulting the `MLFLOW_ALLOW_PICKLE_DESERIALIZATION` configuration. This complete omission allowed untrusted model artifacts to trigger arbitrary remote code execution (RCE), entirely bypassing operator security controls.

### 🏆 Featured Security Discovery: CVE-2026-96775
* **Project:** MLflow (`mlflow/mlflow`)
* **Vulnerability:** Deserialization Safety Switch Extension-Bypass / Remote Code Execution - CVSS 8.8
* **Official Advisory:** [CVE-2026-96775](https://nvd.nist.gov/vuln/detail/CVE-2026-96775) | [VU#369093](https://kb.cert.org/vuls/id/369093)
* **Impact:** Discovered a security control bypass in MLflow's `dspy` model flavor where the `MLFLOW_ALLOW_PICKLE_DESERIALIZATION` safety switch was only evaluated if the model path ended in `.pkl`. Supplying a directory or non-`.pkl` file path routed execution directly into `cloudpickle`, permitting arbitrary remote code execution (RCE) via malicious MLmodel artifacts even when pickle deserialization was explicitly disabled by the operator.

### 🏆 Featured Security Discovery: CVE-2026-86840
* **Project:** Bifrost Substrate Pallets (`bifrost-finance/bifrost`)
* **Vulnerability:** Improper Authorization / Commission Attribution Manipulation - CVSS 9.1
* **Official Advisory:** [CVE-2026-86840](https://nvd.nist.gov/vuln/detail/CVE-2026-86840)
* **Impact:** Discovered a missing authorization flaw in the `vtoken-minting` and `slpx` pallets where unvalidated `channel_id` parameters allowed any caller to forge mint volume attribution, disproportionately diverting protocol commission payouts away from the Bifrost treasury at zero extra capital cost.

### 🏆 Featured Security Discovery: CVE-2026-80047
* **Project:** Hugging Face Transformers (`huggingface/transformers`)
* **Vulnerability:** Pre-Consent Arbitrary File Write / Local Module Cache Poisoning - CVSS 7.8
* **Official Advisory:** [CVE-2026-80047](https://nvd.nist.gov/vuln/detail/CVE-2026-80047) | [VU#456290](https://kb.cert.org/vuls/id/456290)
* **Impact:** Discovered an arbitrary file write flaw in `GenerativePreTrainedModel.load_custom_generate()` where remote Python modules were fetched and cached locally before evaluating user consent (`trust_remote_code`). An attacker could plant untrusted code in `~/.cache/huggingface/modules` even if the user rejected the execution prompt.

### 🏆 Featured Security Discovery: CVE-2026-46602
* **Project:** Go Core Image Packages (`golang.org/x/image/tiff`)
* **Vulnerability:** Unbounded Memory Allocation / Resource Exhaustion - CVSS 7.5
* **Official Advisory:** [GO-2026-5062](https://pkg.go.dev/vuln/GO-2026-5062) | [GHSA-pwfv-328h-75x9](https://github.com/advisories/GHSA-pwfv-328h-75x9)
* **Impact:** Identified a resource validation flaw where processing maliciously crafted tiled TIFF images forces immediate Out of Memory (OOM) errors and Denial of Service (DoS).

### 🏆 Featured Security Discovery: CVE-2026-12681
* **Project:** Google go-attestation Library
* **Vulnerability:** Improper Input Validation / TPM Hash Injection - CVSS 8.9
* **Official Advisory:** [GHSA-9r4w-jg96-92mv](https://github.com/google/go-attestation/security/advisories/GHSA-9r4w-jg96-92mv)
* **Impact:** Discovered a critical logic flaw in `parseEfiSignatureList()` where a crafted TPM event log can inject arbitrary SHA256 hashes into a verifier's trusted database, causing a compromised boot state to be falsely accepted.

### 🏆 Featured Security Discovery: CVE-2026-25212
* **Project:** Percona Monitoring and Management (PMM)
* **Vulnerability:** Authenticated Remote Code Execution (RCE) - CVSS 9.9
* **Official Advisory:** [GHSA-hm6f-x2ww-p497](https://github.com/advisories/GHSA-hm6f-x2ww-p497)
* **Impact:** Identified a critical flaw allowing full host compromise via reverse shell.

### 🏆 Featured Security Discovery: GHSA-3238-pp48-6m3j
* **Project:** Google Project Oak
* **Vulnerability:** Trusted Execution Environment (TEE) Attestation Bypass
* **Official Advisory:** [GHSA-3238-pp48-6m3j](https://github.com/project-oak/oak/security/advisories/GHSA-3238-pp48-6m3j)
* **Impact:** Discovered a critical validation flaw enabling a complete bypass of enclave security measurements, allowing untrusted hosts to spoof remote attestation states.

### 🏆 Featured Security Discovery: GHSA-gqvg-gmmx-x4hm
* **Project:** MLflow (`mlflow/mlflow`)
* **Vulnerability:** Path Traversal / Arbitrary File Read
* **Official Advisory:** [GHSA-gqvg-gmmx-x4hm](https://github.com/mlflow/mlflow/security/advisories/GHSA-gqvg-gmmx-x4hm)
* **Impact:** Discovered a path traversal flaw in MLflow artifact retrieval endpoints. An attacker could manipulate URI path parameters to bypass directory containment and read arbitrary files directly from the underlying server filesystem.

### 🏆 Featured Security Discovery: GHSA-pj9q-pv45-xq8g
* **Project:** Google Project Oak (`project-oak/oak`)
* **Vulnerability:** Stage0 Firmware Integer Overflow / Memory Corruption
* **Official Advisory:** [GHSA-pj9q-pv45-xq8g](https://github.com/project-oak/oak/security/advisories/GHSA-pj9q-pv45-xq8g)
* **Impact:** Discovered an integer overflow in the `setup_high_allocator` function within the stage0 bootloader firmware. An untrusted host or hypervisor could supply a maliciously crafted E820 memory map entry to trigger silent memory aliasing during heap initialization, leading to enclave memory corruption.

### 🚀 Notable Security Discovery: DojoX XIP Proxy Parameter Allowlisting (`io/proxy/xip`)
- **Project:** DojoX (`dojo/dojox`)
- **Vulnerability:** Untrusted Parameter Acceptance / Request Smuggling or Injection Surface
- **Official Advisory:** [Pull Request #416](https://github.com/dojo/dojox/pull/416)
- **Impact:** Restricted `io/proxy/xip` to accept only expected XIP parameters, reducing unexpected or attacker-controlled query/input handling in proxy requests.

### 🚀 Notable Security Discovery: DojoX URL Encoding & Parameter Isolation (`XmlStore`, `AtomReadStore`, `RailsStore`)
- **Project:** DojoX (`dojo/dojox`)
- **Vulnerability:** URL Parameter Injection / Path Traversal via Unencoded IDs & Query Values
- **Official Advisory:** [Pull Request #417](https://github.com/dojo/dojox/pull/417)
- **Impact:** Hardened `XmlStore`, `AtomReadStore`, and `RailsStore` to keep IDs and query values confined to their intended URL components—preventing crafted inputs from altering request paths, query parameters, or target endpoints.

### 🚀 Notable Security Discovery: DojoX XMPP XML Injection
- **Project:** DojoX (`dojo/dojox`, `dojox/xmpp`)
- **Vulnerability:** XML Injection (CWE-91) 
- **Official Advisory:** [Fix Commit b3aa8ac](https://github.com/dojo/dojox/commit/b3aa8ac347bbd2c7e5e6443ef4705c2300db5d9e)
- **Impact:** Unencoded text from incoming chat messages in `dojox/xmpp` could inject XML commands into a victim's reply, enabling impersonation, roster/contact-list changes, or account takeover on servers supporting password changes.

### 🚀 Notable Security Discovery: DojoX Non-Windows Cryptographic UUID Generation
- **Project:** DojoX (`dojo/dojox`)
- **Vulnerability:** Weak / Predictable Randomness in UUID Generation
- **Official Advisory:** [Pull Request #413](https://github.com/dojo/dojox/pull/413)
- **Impact:** Updated UUID generation outside Windows to use platform cryptography rather than weaker PRNG sources, reducing collision and predictability risk in identifiers.

### 🚀 Notable Security Discovery: DojoX Miller-Rabin Random Base Selection
- **Project:** DojoX (`dojo/dojox`)
- **Vulnerability:** Deterministic / Predictable Primality Testing Bases
- **Official Advisory:** [Pull Request #414](https://github.com/dojo/dojox/pull/414)
- **Impact:** Updated the Miller-Rabin primality test to use random bases, reducing bias and predictability in cryptographic parameter checks.

### 🚀 Notable Security Discovery: DojoX HTML Injection Hardening (`ThumbnailController`, `FileUploader`, Drawing Text)
- **Project:** DojoX (`dojo/dojox`)
- **Vulnerability:** Cross-Site Scripting (XSS) / Unescaped HTML Injection
- **Official Advisory:** [Pull Request #415](https://github.com/dojo/dojox/pull/415)
- **Impact:** Prevented raw HTML text from being injected into the DOM across `ThumbnailController`, `FileUploader`, and drawing text rendering paths.

### 🚀 Notable Security Discovery: c-ares Pre-Handshake Data Cap
- **Project:** c-ares (`c-ares/c-ares`)
- **Vulnerability:** Unbounded Pre-Handshake Data / Resource Exhaustion (Denial of Service)
- **Official Advisory:** [Pull Request #1727](https://github.com/c-ares/c-ares/pull/1727)
- **Impact:** Added a limit on how much data a server can send before the TLS handshake completes (`crypto: limit how much a server can send before the handshake completes`), reducing memory and buffer exhaustion risk from rogue or malformed peers.

### 🚀 Notable Security Discovery: c-ares TLS 1.2 Cipher Suite Hardening
- **Project:** c-ares (`c-ares/c-ares`)
- **Vulnerability:** Weak / Overly Broad TLS 1.2 Cipher Suite Negotiation
- **Official Advisory:** [Pull Request #1696](https://github.com/c-ares/c-ares/pull/1696)
- **Impact:** Hardened TLS 1.2 configuration (`tls: offer only recommended TLS 1.2 cipher suites`) to restrict offered ciphers to recommended sets, reducing downgrade and weak-cryptography exposure during DNS-over-TLS handshakes.

### 🚀 Notable Security Discovery: c-ares Post-Handshake Message Limit Enforcement
- **Project:** c-ares (`c-ares/c-ares`)
- **Vulnerability:** Resource Exhaustion / Unbounded Post-Handshake TLS Messages (Denial of Service)
- **Official Advisory:** [Pull Request #1700](https://github.com/c-ares/c-ares/pull/1700)
- **Impact:** Addressed a post-handshake message limit issue by tracking the limit on connection state rather than per read call—preventing servers from keeping TLS connections alive indefinitely across both OpenSSL and Schannel backends.

### 🚀 Notable Security Discovery: c-ares `ARES_FLAG_NOENV` TLS Certificate Environment Handling
- **Project:** c-ares (`c-ares/c-ares`)
- **Vulnerability:** Environment Trust-Store Configuration / TLS Verification Impact
- **Official Advisory:** [Pull Request #1697](https://github.com/c-ares/c-ares/pull/1697)
- **Impact:** Addressed `ARES_FLAG_NOENV` ignoring `SSL_CERT_FILE` and `SSL_CERT_DIR` during TLS setup, including OpenSSL 3.6/4.1 compatibility checks and documentation updates (`FEATURES.md`, `ares_init_options.3`) warning that strict DNS-over-TLS verification can fail on platforms (such as iOS) lacking default system trust anchors.

### 🚀 Notable Security Discovery: FFmpeg Filter Integer Overflow Protection (`deband`, `edgedetect`, `pullup`)
- **Project:** FFmpeg (`FFmpeg/FFmpeg`)
- **Vulnerability:** Integer Overflow / Arithmetic Bounds Safety in Video Filters
- **Official Advisory:** [Pull Request #26936](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls/26936)
- **Impact:** Hardened arithmetic handling in FFmpeg's `deband`, `edgedetect`, and `pullup` filters to guard against integer overflows during filter processing (pending `Signed-off-by` trailer for merge).

### 🚀 Notable Security Discovery: DojoX Preview & HTML Format Script Execution
- **Project:** DojoX (`dojo/dojox`)
- **Vulnerability:** Cross-Site Scripting (XSS) / Unintended Script Execution in HTML Formatting
- **Official Advisory:** [Pull Request #363](https://github.com/dojo/dojox/pull/363)
- **Impact:** Prevented `Preview` and `html/format` utilities from executing scripts embedded inside HTML content, reducing client-side script execution risk during rendering/formatting.

### 🚀 Notable Security Discovery: Dijit Editor Script Execution on Content Handling
- **Project:** Dojo Dijit (`dojo/dijit`)
- **Vulnerability:** Cross-Site Scripting (XSS) / Unintended Script Execution in RichText Editor
- **Official Advisory:** [Pull Request #232](https://github.com/dojo/dijit/pull/232)
- **Impact:** Addressed a flaw in `editor/RichText.js` where scripts contained within editor content could execute during teardown/close handling; proposed refactoring content-discard behavior into the `close()` flow.

### 🚀 Notable Security Discovery: SQLite `concat_ws()` Uninitialized Heap Read
- **Project:** SQLite (`sqlite/sqlite`)
- **Vulnerability:** Uninitialized Heap Memory Disclosure (UTF-16 BLOB Separator)
- **Official Advisory:** [SQLite Forum Post](https://sqlite.org/forum/forumpost/7fda32b56355f54e55b735766031d1eae36fd0fdedebe15a1508cc39b1884925) · [Fix 74962f1a24](https://sqlite.org/src/info/74962f1a24)
- **Impact:** In `concatwsFunc()`, calling `sqlite3_value_bytes()` before `sqlite3_value_text()` on a UTF-16 BLOB separator caused `concatFuncCore()` to copy pre-conversion byte counts from the translated UTF-8 buffer, leaking uninitialized heap bytes into query results.

### 🚀 Notable Security Discovery: SQLite `CAST()` `MEM_FromBind` Contract Bypass
- **Project:** SQLite (`sqlite/sqlite`)
- **Vulnerability:** API Contract Bypass / Stale `MEM_FromBind` Flag in `CAST()`
- **Official Advisory:** [SQLite Forum Post](https://sqlite.org/forum/forumpost/7fda32b56355f54e55b735766031d1eae36fd0fdedebe15a1508cc39b1884925) · [Fix c0fc81d85b](https://sqlite.org/src/info/c0fc81d85b)
- **Impact:** Manual flag-clearing branches in `sqlite3VdbeMemCast()` (BLOB and TEXT affinity paths) omitted `MEM_FromBind`, allowing `CAST(?1 AS TEXT)` and `CAST(?1 AS BLOB)` to retain `sqlite3_value_frombind() == 1` and satisfy `fts3_tokenizer()`'s bound-parameter check.

### 🚀 Notable Security Discovery: Dijit Editor XSS via `_djrealurl` Attribute Handling
- **Project:** Dojo Dijit (`dojo/dijit`)
- **Vulnerability:** Cross-Site Scripting (XSS) / Unsafe HTML String Construction
- **Official Advisory:** [Commit e2f3576](https://github.com/dojo/dijit/commit/e2f357643a13576b91518912df60207711e9f267) (GHSA-xhrc-h44p-c4m4)
- **Impact:** Embedding `_djrealurl` inside HTML strings in the Dijit Editor allowed crafted values to break out of markup and trigger XSS. Patched by assigning `_djrealurl` directly on DOM nodes instead of string interpolation.

### 🚀 Notable Security Discovery: Dojo Prototype Mutation via Unfiltered `__proto__` Assignments
- **Project:** Dojo Toolkit (`dojo/dojo`)
- **Vulnerability:** Prototype Pollution / Unchecked `__proto__` Key Assignment
- **Official Advisory:** [Pull Request #479](https://github.com/dojo/dojo/pull/479)
- **Impact:** Copying parsed `__proto__` keys into fresh objects via `obj[key] = value` in `dojo/promise/all`, `RouterBase`, and `dom-form` altered target prototypes instead of setting own properties—enabling inherited attribute/property injection (e.g., `for...in` / `domAttr.set`), prototype loss, and array inheritance. Patched in PR #479 by skipping `__proto__`.


### 🚀 Notable Security Discovery: nsjail nstun Unconfigured IP Family Packet Rejection Flaw
- **Project:** nsjail (`google/nsjail`)
- **Vulnerability:** Improper Input Validation / Unconfigured Protocol Family Packet Handling
- **Official Advisory:** [Pull Request #410](https://github.com/google/nsjail/pull/410)
- **Impact:** Identified a flaw in `nstun` where packets belonging to unconfigured IP address families were not explicitly rejected during network isolation handling. This could allow unexpected or unconfigured IP family traffic to bypass intended address-family boundaries or trigger unintended routing/parsing behavior within isolated network environments. Fixed in PR #410 by rejecting packets for unconfigured IP families.


### 🚀 Notable Security Discovery: Google API Go Client ES256 Signature Length Denial-of-Service
- **Project:** Google API Go Client (`googleapis/google-api-go-client`)
- **Vulnerability:** Unchecked Signature Length / Panic-based Denial-of-Service (DoS)
- **Official Advisory:** [Pull Request #3668](https://github.com/googleapis/google-api-go-client/pull/3668)
- **Impact:** Identified a denial-of-service vulnerability in JSON Web Token (JWT) validation logic where unvalidated ES256 signature lengths in `idtoken.Validate` could trigger runtime panics or fatal indexing errors when processing malformed or crafted signature payloads. Fixed in PR #3668 by enforcing strict byte-length validations on signature inputs prior to cryptographic verification, preventing potential service disruptions.

### 🚀 Notable Security Discovery: TensorFlow DecodeCompressed Unbounded Memory Allocation / OOM Hardening
- **Project:** TensorFlow (`tensorflow/tensorflow`)
- **Vulnerability:** Unbounded Memory Allocation / Out-of-Memory (OOM) Denial-of-Service (DoS)
- **Official Advisory:** [Pull Request #123846](https://github.com/tensorflow/tensorflow/pull/123846)
- **Impact:** Identified an unconstrained resource allocation vulnerability in TensorFlow's `DecodeCompressed` operation. Processing specially crafted compressed input streams (such as GZIP payloads) without strict size boundaries or proper buffer management allowed malicious inputs to trigger excessive memory allocations, resulting in Out-Of-Memory (OOM) crashes and system Denial-of-Service. Hardened in PR #123846 by standardizing decompression size limit constants, ensuring immediate buffer freeing upon error conditions, and adding rigorous GZIP validation acceptance tests.

### 🚀 Notable Security Discovery: Google ADK-Python Skill ID Path Traversal / GCS Blob Validation
* **Project:** Google ADK for Python (`google/adk-python`)
* **Vulnerability:** Path Traversal / Arbitrary File Access via GCS Blob Lookups
* **Official Advisory:** [Pull Request #6689](https://github.com/google/adk-python/pull/6689)
* **Impact:** Identified a path traversal vulnerability in skill asset retrieval where `skill_id` path segments were utilized directly without sufficient sanitization or validation prior to constructing Google Cloud Storage (GCS) blob URIs. This flaw could allow an attacker to supply manipulated path parameters to traverse directories, access unauthorized bucket objects, or read arbitrary files stored within cloud infrastructure.

### 🚀 Notable Security Discovery: Google ADK-Java Session Ownership Authorization Flaw
* **Project:** Google ADK for Java (`google/adk-java`)
* **Vulnerability:** Missing Authorization / Insecure Direct Object Reference (IDOR) / Session Takeover
* **Official Advisory:** [Pull Request #1435](https://github.com/google/adk-java/pull/1435)
* **Impact:** Identified an authorization bypass in `VertexAiSessionService.listEvents` where session event retrieval lacked proper session ownership verification. This enabled an Insecure Direct Object Reference (IDOR) vulnerability, allowing authenticated actors to query or inspect event streams of arbitrary, unauthorized user sessions. Fixed in PR #1435 by strictly enforcing session ownership checks prior to returning session history and event data.

### 🚀 Notable Security Discovery: Google ADK-Python Bigtable View Parameter State Isolation Flaw
* **Project:** Google ADK for Python (`google/adk-python`)
* **Vulnerability:** Caller-Writable State Parameter Pollution / Unauthorized Parameter Resolution
* **Official Advisory:** [Pull Request #7132](https://github.com/google/adk-python/pull/7132) (Commit `57e8bc6`)
* **Impact:** Identified a security flaw where Bigtable integration logic resolved view parameters directly from caller-writable state without proper validation or isolation. This permitted untrusted input or malicious payload injection via agent state parameters to manipulate view resolution, potentially leading to unauthorized data access, parameter tampering, or unintended database interaction in multi-tenant or agent-driven workflows. Fixed in PR #7132 by stripping caller-writable state resolution for sensitive view configurations.

### 🚀 Notable Security Discovery: Cross-Session State Isolation in Google ADK-JS
* **Project:** Google Agent Development Kit for JavaScript (`google/adk-js`)
* **Vulnerability:** Cross-Session Data Leakage / Improper Isolation
* **Official Advisory:** [PR #887](https://github.com/google/adk-js/pull/887)
* **Impact:** Identified a sandboxing flaw in `ContainerCodeExecutor` where a single Docker container was reused across every session served by a long-lived agent instance instead of being isolated per session. This allowed files, environment variables, and background processes from one session to leak into a completely unrelated session's code execution. Fixed by introducing per-session container tracking keyed on `(appName, userId, session.id)`, restoring full isolation between sessions.

### 🚀 Notable Security Discovery: FFmpeg Vulkan Staging Buffer Heap-Buffer-Overflow / Out-of-Bounds Copy
- **Project:** FFmpeg (`FFmpeg/FFmpeg`)
- **Vulnerability:** Heap Buffer Overflow (Read/Write) via Staging Buffer Copy
- **Official Advisory:** [Pull Request #25249](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls/25249)
- **Impact:** Identified an out-of-bounds heap buffer overflow in FFmpeg's Vulkan hardware context (`avutil/hwcontext_vulkan`) during frame staging buffer transfers (`copy_buffer_data()`). Because operations copied `FFABS(linesize)` bytes per row without verifying whether the final row extended to the full linesize, upload operations triggered heap-buffer-overflow reads and download operations triggered heap-buffer-overflow writes past the end of the frame buffer. Fixed in PR #25249 by ensuring only the exact bytes of the visible rows are copied.

### 🚀 Notable Security Discovery: FFmpeg MOV Demuxer `iinf`/`infe` Size Validation
* **Project:** FFmpeg (`FFmpeg/FFmpeg`)
* **Vulnerability:** Defense-in-Depth Size Budget Validation / Input Bounds Check
* **Official Advisory:** [PR #25006](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls/25006)
* **Impact:** Identified a defensive input validation gap in `mov_read_iinf()` where individual `infe` sub-box sizes were read directly from the bitstream without checking against the remaining capacity of the enclosing `iinf` atom. Hardened the parser by enforcing running size budget checks, matching similar safety boundaries applied across neighboring MOV/MP4 container boxes.

### 🚀 Notable Security Discovery: Google XNNPACK Requantization Integer Overflow
* **Project:** Google XNNPACK (`google/XNNPACK`)
* **Vulnerability:** Integer Overflow / Memory Corruption
* **Official Advisory:** [Pull Request #10934](https://github.com/google/XNNPACK/pull/10934)
* **Impact:** Identified an integer overflow vulnerability in the qc2w/qc4w requantization scale allocation logic within the XNNPACK library. This flaw could lead to undersized memory allocations, resulting in heap memory corruption or out-of-bounds writes when processing maliciously crafted tensor operations. Fixed in PR #10934 by correcting the allocation size calculations.

### 🚀 Notable Security Discovery: Google ADK-Python OAuth2 Credential Leak in Tracing
* **Project:** Google ADK for Python (`google/adk-python`)
* **Vulnerability:** Unredacted Credential Exposure / Sensitive Data Logging
* **Official Advisory:** [Pull Request #6957](https://github.com/google/adk-python/pull/6957)
* **Impact:** Identified an unredacted credential logging vulnerability in the `trace_tool_call` function where OAuth2 client secrets and access tokens were emitted in plain text during tool execution tracing. This posed a risk of sensitive token exposure via telemetry data, application logs, or external monitoring streams. Addressed in PR #6957 by introducing automated token and secret redaction logic prior to trace serialization.

### 🚀 Notable Security Discovery: Google ADK-JS Agent Card RPC Origin Pinning Flaw
* **Project:** Google ADK for JavaScript (`google/adk-js`)
* **Vulnerability:** Cross-Origin RPC Redirection / Origin Pinning Gap
* **Official Advisory:** [Pull Request #829](https://github.com/google/adk-js/pull/829)
* **Impact:** Identified a security flaw in agent card processing where fetched agent cards could specify arbitrary RPC URLs without validating or restricting them to the originating domain. This enabled potential cross-origin RPC redirection or data exposure to untrusted endpoints. Fixed in PR #829 by strictly pinning all RPC URLs to the origin from which the agent card was retrieved.

### 🚀 Notable Security Discovery: Google ADK-Python Shared Node Agent Mutation Flaw
* **Project:** Google ADK for Python (`google/adk-python`)
* **Vulnerability:** Unintended State Mutation / Execution State Leak
* **Official Advisory:** [Pull Request #7173](https://github.com/google/adk-python/pull/7173)
* **Impact:** Identified an issue in `run_llm_agent_as_node` where executing an LLM agent directly mutated the shared node agent instance rather than preserving state isolation. This unhandled mutation could lead to state leaks, race conditions, or unexpected side effects across concurrent agent workflow executions. Fixed in PR #7173 by ensuring node agent instances are handled immutably.

### 🚀 Notable Security Discovery: Google ADK-Go Unbounded WebSocket Payload / DoS
* **Project:** Google ADK for Go (`google/adk-go`)
* **Vulnerability:** Unbounded Resource Consumption / Denial-of-Service (DoS)
* **Official Advisory:** [Issue #1666](https://github.com/google/adk-go/issues/1666) | [Pull Request #1664](https://github.com/google/adk-go/pull/1664)
* **Impact:** Identified missing payload size restrictions on the `/run_live` WebSocket endpoint. An attacker could send unconstrained WebSocket frames to trigger excessive memory allocation and system resource exhaustion, leading to application crashes and Denial-of-Service. Resolved in PR #1664 by enforcing strict message size limits during WebSocket read operations.

### 🚀 Notable Security Discovery: OpenXLA XLA ShardingParam Integer Overflow & Division-by-Zero
* **Project:** OpenXLA XLA (`openxla/xla`)
* **Vulnerability:** Unvalidated Deserialization / Integer Overflow / Denial-of-Service Risk
* **Official Advisory:** [Pull Request #46773](https://github.com/openxla/xla/pull/46773)
* **Impact:** Discovered unguarded integer overflows and missing input validation during `ShardingParam` deserialization. Malformed sharding parameters could lead to arithmetic wrapping or division-by-zero exceptions, enabling potential Denial-of-Service (DoS) crashes during tensor compiler execution and distributed model transformations.

### 🚀 Notable Security Discovery: Google Sandboxed API Writable Root in Shared Mount Namespace
* **Project:** Google Sandboxed API (`google/sandboxed-api`)
* **Vulnerability:** Improper Mount Isolation / Sandbox Boundary Bypass Risk
* **Official Advisory:** [Pull Request #183](https://github.com/google/sandboxed-api/pull/183)
* **Impact:** Identified a mount isolation gap in Sandbox2's `EnableSharedMountNamespace()` where shared mount namespaces failed to reject a writable root filesystem. Enforced explicit read-only root validation during namespace initialization, preventing sandboxed processes from altering host mount points or compromising sandbox isolation boundaries.

### 🚀 Notable Security Discovery: Google XNNPACK Integer Overflow in Sparse Convolution Weights Size
* **Project:** Google XNNPACK (`google/XNNPACK`)
* **Vulnerability:** Integer Overflow / Memory Allocation Flaw
* **Official Advisory:** [Pull Request #11245](https://github.com/google/XNNPACK/pull/11245)
* **Impact:** Identified an integer overflow vulnerability in `convolution-nchw.c` when calculating `packed_weights_size` for sparse convolution operators. Added explicit bounds checking to guard against integer wrapping during weight packing size calculations, preventing potential out-of-bounds memory allocations or heap corruption during model initialization.

### 🚀 Notable Security Discovery: Google ADK Python MCP Tool Description Fencing
* **Project:** Google ADK Python (`google/adk-python`)
* **Vulnerability:** Improper Boundary Fencing / Prompt Injection Risk
* **Official Advisory:** [Pull Request #6971](https://github.com/google/adk-python/pull/6971)
* **Impact:** Identified a logic gap where Model Context Protocol (MCP) tool descriptions lacked proper boundary fencing before being processed by the agent. Implemented structural fencing to isolate these descriptions, mitigating the risk of prompt injection and ensuring that untrusted tool descriptions cannot be parsed as core system instructions.

### 🚀 Notable Security Discovery: Google go-github URL Path Injection / Unescaped Environment Names
* **Project:** Google `go-github` (`github.com/google/go-github`)
* **Vulnerability:** Improper Input Sanitization / URL Path Injection Risk
* **Official Advisory:** [Pull Request #4536](https://github.com/google/go-github/pull/4536)
* **Impact:** Identified unescaped environment name parameters used in REST API URL path construction across multiple client endpoints. Added proper URL path escaping (`url.PathEscape`) to prevent path traversal, unexpected endpoint routing, or API parameter injection when handling environment names containing slashes or special characters.

### 🚀 Notable Security Discovery: Google ADK JS Incomplete Agent Resolution on Session Resumption
* **Project:** Google ADK JS (`google/adk-js`)
* **Vulnerability:** Improper State Handling / Incomplete Agent Resolution
* **Official Advisory:** [Pull Request #810](https://github.com/google/adk-js/pull/810)
* **Impact:** Discovered a logic flaw during session and workflow resumption where agent resolution checked only the initial function response in multi-tool event payloads. Updated the resolution path to evaluate every function response, preventing execution desynchronization or unintended agent fallbacks during resumed operations.

### 🚀 Notable Security Discovery: Google ADK Python Auth-Gated Tool Call Authorization Bypass
* **Project:** Google ADK Python (`google/adk-python`)
* **Vulnerability:** Authorization Bypass / Improper Function Call Validation
* **Official Advisory:** [Pull Request #6474](https://github.com/google/adk-python/pull/6474)
* **Impact:** Discovered an authorization flaw where auth-gated tool execution could be resumed without verifying the function call author. Added strict authorship validation to prevent unauthorized or untrusted events from resuming and executing auth-gated tool operations.

### 🚀 Notable Security Discovery: Google ADK Go Cross-Origin Card Interface Redirection
* **Project:** Google ADK Go (`google/adk-go`)
* **Vulnerability:** Cross-Origin Redirection / Improper Origin Validation
* **Official Advisory:** [Pull Request #1418](https://github.com/google/adk-go/pull/1418)
* **Impact:** Discovered an origin validation vulnerability where `NewAgentCardProvider` trusted declared RPC interface URLs without verifying origin boundaries. Added `validateCardInterfaceOrigins` to enforce strict origin parity checks on fetched agent card interface URLs, preventing malicious cross-origin traffic redirection.

### 🚀 Notable Security Discovery: Google ADK Java Indirect Prompt Injection via Unfenced Relayed Content
* **Project:** Google ADK Java (`google/adk-java`)
* **Vulnerability:** Indirect Prompt Injection / Instruction Override
* **Official Advisory:** [Pull Request #1441](https://github.com/google/adk-java/pull/1441)
* **Impact:** Discovered an indirect prompt injection vulnerability where unfenced content relayed between agents could be misinterpreted as authoritative instructions by the receiving language model. Implemented structural fencing with explicit boundary delimiters to isolate relayed payloads from system prompts.

### 🚀 Notable Security Discovery: Google ADK Go Unsafe A2A Metadata Execution Path Hijacking
* **Project:** Google ADK Go (`google/adk-go`)
* **Vulnerability:** Agent-to-Agent (A2A) Metadata Injection / Control Flow Hijacking
* **Official Advisory:** [Pull Request #1226](https://github.com/google/adk-go/pull/1226)
* **Impact:** Discovered a security flaw in Agent-to-Agent (A2A) peer communications where unsanitized `transferToAgent` metadata was processed. A malicious remote agent could manipulate metadata parameters to force unauthorized agent redirection and hijack local execution paths.

### 🚀 Notable Security Discovery: TensorFlow Unvalidated Op Attributes Code Injection
* **Project:** TensorFlow (`tensorflow/tensorflow`)
* **Vulnerability:** Code Injection / Unvalidated Op Attributes
* **Official Advisory:** [Pull Request #124374](https://github.com/tensorflow/tensorflow/pull/124374)
* **Impact:** Discovered a code injection flaw resulting from missing validation on Op attributes and execution arguments during graph compilation. Maliciously crafted operator attributes could be leveraged to execute arbitrary code within TensorFlow execution contexts.

### 🚀 Notable Security Discovery: Google ADK JS OAuth2 & Service Account Credential Leakage
* **Project:** Google ADK JS (`google/adk-js`)
* **Vulnerability:** Sensitive Data Exposure / Unsanitized A2A Credential Forwarding
* **Official Advisory:** [Pull Request #767](https://github.com/google/adk-js/pull/767)
* **Impact:** Discovered a credential exposure vulnerability where OAuth2 tokens and service account credentials were included in Agent-to-Agent (A2A) payload forwards. Enforced automated credential scrubbing prior to transmitting execution contexts to remote peers.

### 🚀 Notable Security Discovery: Google ADK JS Dev Server DNS Rebinding
* **Project:** Google ADK JS (`google/adk-js`)
* **Vulnerability:** DNS Rebinding / Host Header Validation Bypass
* **Official Advisory:** [Pull Request #744](https://github.com/google/adk-js/pull/744)
* **Impact:** Discovered a DNS rebinding vulnerability in the local development server. Implemented strict host header enforcement and origin validation to prevent malicious cross-origin websites from accessing the local ADK dev environment.

### 🚀 Notable Security Discovery: Google ADK JS Non-Agent Event Tool Confirmation Bypass
* **Project:** Google ADK JS (`google/adk-js`)
* **Vulnerability:** Authorization Bypass / Unsanitized Event Resumption
* **Official Advisory:** [Pull Request #755](https://github.com/google/adk-js/pull/755)
* **Impact:** Discovered an authorization flaw allowing tool confirmations to be resumed from events not authored by the local agent. Added validation to reject unauthorized tool confirmation payloads originating from non-agent-authored events.

### 🚀 Notable Security Discovery: Google Project Oak OrderedCrypter Nonce Desynchronization DoS
* **Project:** Google Project Oak (`project-oak/oak`)
* **Vulnerability:** Unauthenticated Nonce State Advancement / Denial of Service
* **Official Advisory:** [Pull Request #5162](https://github.com/project-oak/oak/pull/5162) | [Commit 33e1d29](https://github.com/project-oak/oak/commit/33e1d2930ac866d1a229402f82bbd9d696b70baa)
* **Impact:** Discovered a vulnerability in the `OrderedCrypter` component where the receive-side nonce counter advanced prior to successful AEAD authentication. An unauthenticated attacker transmitting forged or corrupted encrypted frames could force premature nonce increments, triggering permanent session desynchronization and Denial of Service (DoS).

### 🚀 Notable Security Discovery: Google ADK Go Tool Confirmation Authorization Bypass
* **Project:** Google ADK Go (`google/adk-go`)
* **Vulnerability:** Authorization Bypass / Unsanitized Event Execution
* **Official Advisory:** [Pull Request #1357](https://github.com/google/adk-go/pull/1357)
* **Impact:** Discovered an authorization flaw where remote Agent-to-Agent (A2A) peers could forge tool confirmation requests resumed from non-agent-authored events, bypassing human-in-the-loop validation gates. Enforced strict author checks to ensure tool execution confirmations are only processed when initiated by the local agent.

### 🚀 Notable Security Discovery: gRPC Channelz TextEncode Large Message Truncation
* **Project:** gRPC (`grpc/grpc`)
* **Vulnerability:** Improper Output Handling / Buffer Truncation
* **Official Advisory:** [Commit 92c56b6](https://github.com/grpc/grpc/commit/92c56b6fa00996961ef4ab706e4b858ef15e471d)
* **Impact:** Discovered a truncation flaw in the `channelz::TextEncode()` large-message fallback mechanism. Unsafe string boundary handling during socket and channel state serialization could trigger message truncation, resulting in malformed diagnostic logs or incomplete telemetry output.

### 🚀 Notable Security Discovery: Google ADK Python RestApiTool Path Parameter Encoding Flaw
* **Project:** Google ADK Python (`google/adk-python`)
* **Vulnerability:** Path Traversal / Improper URL Input Encoding
* **Official Advisory:** [Pull Request #6676](https://github.com/google/adk-python/pull/6676)
* **Impact:** Discovered an improper input encoding vulnerability in `RestApiTool` path parameter handling. Failure to percent-encode user-supplied path parameter values allowed reserved characters and traversal sequences to manipulate constructed REST API endpoint paths, potentially enabling unauthorized endpoint access or parameter injection.

### 🚀 Notable Security Discovery: TensorFlow Lite Select Kernel Stack Buffer Overflow
* **Project:** TensorFlow (`tensorflow/tensorflow`)
* **Vulnerability:** Stack-based Buffer Overflow / Unbound Array Access
* **Official Advisory:** [Pull Request #125223](https://github.com/tensorflow/tensorflow/pull/125223)
* **Impact:** Discovered a stack buffer overflow vulnerability in TensorFlow Lite's `Select` reference kernel due to fixed-size stack allocation for tensor shapes. Processing malformed models containing tensors with rank greater than 8 exceeded array boundaries, leading to stack memory corruption or runtime crashes during inference.

### 🚀 Notable Security Discovery: Tink C++ Ed25519 PEM VLA Stack Safety Fix
* **Project:** Google Tink C++ (`tink-crypto/tink-cc`)
* **Vulnerability:** Variable-Length Array (VLA) Unsafe Allocation / Stack Overflow Risk
* **Official Advisory:** [Pull Request #27](https://github.com/tink-crypto/tink-cc/pull/27)
* **Impact:** Discovered non-standard Variable-Length Array (VLA) usage during Ed25519 PEM public-key buffer allocation. Migrated the dynamic stack allocation to a fixed-size `std::array` to prevent stack boundary exhaustion, undefined behavior, and potential stack overflow vulnerabilities.

### 🚀 Notable Security Discovery: TensorFlow Lite Buffer Bounds Check Arithmetic Overflow
* **Project:** TensorFlow (`tensorflow/tensorflow`)
* **Vulnerability:** Arithmetic Overflow / Out-of-Bounds Memory Access
* **Official Advisory:** [Pull Request #123910](https://github.com/tensorflow/tensorflow/pull/123910)
* **Impact:** Discovered an arithmetic overflow vulnerability in TFLite buffer bounds checking logic during model deserialization (`tflite::Verify`). Processing malformed FlatBuffer models allowed boundary validation checks to be bypassed, leading to out-of-bounds memory access, heap corruption, or runtime crashes.

### 🚀 Notable Security Discovery: Google ADK JS Zip-Slip Blacklist Bypass
* **Project:** Google ADK JS (`google/adk-js`)
* **Vulnerability:** Path Traversal / Zip-Slip Blacklist Bypass
* **Official Advisory:** [Pull Request #621](https://github.com/google/adk-js/pull/621)
* **Impact:** Discovered a Zip-Slip bypass vulnerability in archive extraction routines where blacklist-based path validation was insufficient. An attacker supplying a maliciously structured archive could bypass path checks to write or overwrite arbitrary files outside the target extraction directory on the underlying host filesystem.

### 🚀 Notable Security Discovery: Go SSH Channel Stall Denial of Service
* **Project:** Go Extended Cryptography Library (`golang/go` / `x/crypto`)
* **Vulnerability:** Unhandled Protocol State Transition / Denial of Service
* **Official Advisory:** [Issue #80333](https://github.com/golang/go/issues/80333)
* **Impact:** Discovered a channel stall vulnerability in the `x/crypto/ssh` package where unhandled protocol state transitions caused concurrent SSH channel handlers to deadlock or hang indefinitely. An unauthenticated or authenticated client could exploit this to exhaust server connections and trigger a Denial of Service (DoS).

### 🚀 Notable Security Discovery: XNNPACK Space-to-Depth Integer Overflow
* **Project:** Google XNNPACK (`google/XNNPACK`)
* **Vulnerability:** Integer Overflow / Heap-based Buffer Overflow
* **Official Advisory:** [Pull Request #10907](https://github.com/google/XNNPACK/pull/10907)
* **Impact:** Discovered an integer overflow vulnerability during output buffer calculation in the space-to-depth operator. Supplying oversized or maliciously structured tensor dimensions through public API calls could bypass buffer bounds checks, leading to heap memory corruption or runtime crashes.

### 🚀 Notable Security Discovery: Google ADK JS Unsafe A2A Metadata Control Flow Redirection
* **Project:** Google ADK JS (`google/adk-js`)
* **Vulnerability:** Agent-to-Agent (A2A) Metadata Injection / Control Flow Hijacking
* **Official Advisory:** [Pull Request #596](https://github.com/google/adk-js/pull/596)
* **Impact:** Discovered a security flaw in Agent-to-Agent (A2A) communications where untrusted peer-supplied `transferToAgent` metadata was processed without sanitization. A malicious remote agent could manipulate execution metadata to force unauthorized agent redirection and hijack local control flow.

### 🚀 Notable Security Discovery: OpenXLA / TensorFlow Shape Proto Integer Overflow
* **Project:** OpenXLA & TensorFlow (`openxla/xla` / `tensorflow/tensorflow`)
* **Vulnerability:** Integer Overflow / Out-of-Bounds Memory Access
* **Official Advisory:** [OpenXLA PR #46403](https://github.com/openxla/xla/pull/46403) | [OpenXLA PR #46495](https://github.com/openxla/xla/pull/46495) | [TensorFlow PR #124350](https://github.com/tensorflow/tensorflow/pull/124350)
* **Impact:** Discovered an integer overflow vulnerability in `Shape::FromProto` shape deserialization logic. Processing malformed proto definitions with oversized array bounds could bypass shape validation, leading to out-of-bounds memory access, heap corruption, or runtime crashes across OpenXLA and TensorFlow graph compilers.

### 🚀 Notable Security Discovery: XNNPACK Batch Matrix Multiply Integer Overflow
* **Project:** Google XNNPACK (`google/XNNPACK`)
* **Vulnerability:** Integer Overflow / Heap-based Buffer Overflow
* **Official Advisory:** [Pull Request #10842](https://github.com/google/XNNPACK/pull/10842)
* **Impact:** Discovered an integer overflow vulnerability in the batch matrix multiplication operator when calculating packed weights allocation size. An attacker supplying oversized, caller-controlled tensor dimensions through public API calls could trigger heap memory corruption or runtime crashes.

### 🚀 Notable Security Discovery: OpenXLA Buffer Allocation Boundary Validation Flaw
* **Project:** OpenXLA Compiler (`openxla/xla`)
* **Vulnerability:** Out-of-Bounds Memory Access / Improper Input Validation
* **Official Advisory:** [Pull Request #46105](https://github.com/openxla/xla/pull/46105)
* **Impact:** Discovered a validation vulnerability in `BufferAssignment::FromProto` where assigned buffer allocation offsets and sizes were deserialized without verifying boundary limits. Loading malformed or untrusted HLO proto definitions allowed unvalidated offsets to trigger out-of-bounds memory access, heap corruption, or unexpected compiler crashes.

### 🚀 Notable Security Discovery: XNNPACK Deconvolution Kernel Calculation Memory Corruption
* **Project:** Google XNNPACK (`google/XNNPACK`)
* **Vulnerability:** Integer Overflow / Heap-based Buffer Overflow
* **Official Advisory:** [Pull Request #10834](https://github.com/google/XNNPACK/pull/10834)
* **Impact:** Identified an integer overflow flaw during kernel-size dimension calculations in the deconvolution operator. Processing maliciously crafted layer parameters bypassed spatial memory bounds, leading to heap buffer overflows and unexpected memory corruption.

### 🚀 Notable Security Discovery: Go SSH Private Key Parameter Validation Bypass
* **Project:** Go Extended Cryptography Library (`golang/go` / `x/crypto`)
* **Vulnerability:** Cryptographic Parameter Validation Bypass / Improper Input Validation
* **Official Advisory:** [Issue #80418](https://github.com/golang/go/issues/80418)
* **Impact:** Discovered a vulnerability in the `ssh.ParseDSAPrivateKey()` function where ASN.1 DER-encoded DSA private keys are processed without verifying the mathematical validity of their core cryptographic parameters (p, q, and g). An application parsing a maliciously structured or malformed private key could be forced into intense CPU exhaustion (Denial of Service), trigger runtime panics, or experience unpredictable cryptographic failures during signature and verification operations.

### 🚀 Notable Security Discovery: Go SSH Client Terminal Escape Sequence Injection
* **Project:** Go Extended Cryptography Library (`golang/go` / `x/crypto`)
* **Vulnerability:** Improper Input Sanitization / ANSI Escape Sequence Injection
* **Official Advisory:** [Issue #80302](https://github.com/golang/go/issues/80302)
* **Impact:** Discovered a vulnerability in the `ssh.BannerDisplayStderr()` helper function where pre-authentication SSH banners were streamed directly to `os.Stderr` without data sanitization. A malicious or compromised server could inject arbitrary ANSI escape codes to execute terminal spoofing, manipulate clipboards, or potentially exploit underlying terminal emulator vulnerabilities on the client side.

### 🚀 Notable Security Discovery: gVisor Mount Isolation Bypass
* **Project:** Google gVisor Container Sandbox (`google/gvisor`)
* **Vulnerability:** Mount Namespace Security / Container Isolation Bypass
* **Official Advisory:** [Issue #13481](https://github.com/google/gvisor/issues/13481) | [Pull Request #13482](https://github.com/google/gvisor/pull/13482)
* **Impact:** Discovered a sandbox isolation flaw where `open_tree(OPEN_TREE_CLONE)` incorrectly succeeded on `MNT_DETACH` unmounted paths (which strictly returns `EINVAL` on native Linux). This allowed a user with container root privileges to clone and re-attach an intentionally isolated filesystem via `move_mount(2)`, completely breaking container containment boundaries.

### 🚀 Notable Security Discovery: xpub Change-Index Amplification
* **Project:** Trezor Blockbook Service
* **Vulnerability:** Unauthenticated Resource Exhaustion (DoS)
* **Official Advisory:** [Trezor Security](https://trezor.io/vulnerability/unauthenticated-remote-do-s-via-xpub-change-index-amplification)
* **Impact:** Identified an amplification flaw where uncapped change indexes in xpub descriptors forced excessive database lookups and address derivations, filling a global in-memory cache and forcing a complete Out-of-Memory (OOM) server crash.

### 🚀 Notable Security Discovery: Unauthenticated Remote Memory Exhaustion
* **Project:** Trezor Blockbook Service
* **Vulnerability:** Denial of Service (DoS) via Unbounded Timestamp Array
* **Official Advisory:** [Trezor Security](https://trezor.io/vulnerability/unauthenticated-remote-do-s-via-xpub-change-index-amplification)
* **Impact:** Found a flaw in the historical price API allowing unauthenticated remote attackers to pass massive, unbounded timestamp arrays to trigger rapid server memory exhaustion.

### 🚀 Notable Security Discovery: eBPF DDoS Mitigation Logic Failure
* **Project:** PowerDNS dnsdist
* **Vulnerability:** Logic Flaw / Denial of Service (DoS) Mitigation Bypass
* **Official Advisory:** [Pull Request #17287](https://github.com/PowerDNS/pdns/pull/17287)
* **Impact:** Discovered a critical logic error in `bpf-filter.cc` where range-based subnet evaluation queries incorrectly triggered a runtime error, completely breaking active eBPF-based blocking mechanisms and leaving the DNS infrastructure exposed during traffic spikes.

### 🚀 Notable Security Discovery: REST API Permission Boundary Bypass
* **Project:** PowerDNS dnsdist
* **Vulnerability:** Authorization Bypass / Improper Access Control
* **Official Advisory:** [Pull Request #17291](https://github.com/PowerDNS/pdns/pull/17291)
* **Impact:** Identified a security boundary issue where restricted "Read-Only" API tokens could bypass endpoint separation rules to execute unintended state-changing memory actions (such as purging the global packet cache and exploiting CORS misconfigurations), breaking the isolation between read and write access keys.

---
## 🛠️ Active SecOps Monitoring

![Bug Bounty Terminal Dashboard](assets/bug-bounty-terminal.svg?v=1)

### 🛠️ Technical Stack
<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kali-linux&logoColor=white" />
</p>


---
*"Securing the cloud, one exploit at a time."*

![Bug Bounty Target Radar](https://raw.githubusercontent.com/prasanna8585/prasanna8585/master/assets/bug-bounty-radar.svg)




<!--
**prasanna8585/prasanna8585** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
