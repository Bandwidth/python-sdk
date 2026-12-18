# VerificationStatusEnum

The verification status of the toll-free number itself, separate from the status of its most recent submission (see `submissionStatus`).  - `VERIFIED`: The toll-free number is verified. A number becomes `VERIFIED` when Bandwidth's third-party verification partner approves a submission. - `UNVERIFIED`: The toll-free number is not verified. A number becomes `UNVERIFIED` when the partner rejects a submission that does not qualify for resubmission (`resubmitAllowed` is `false`), when the time allowed to resubmit a rejected submission runs out, or when the number is blocked (`blocked` is `true`).  Nothing else changes this field. For example, a verified number with a new submission in progress has `verificationStatus` `VERIFIED` and `submissionStatus` `PENDING`. A verified number whose new submission was rejected has `VERIFIED` and `REJECTED` if the rejection came from Bandwidth's review, or while the submission still qualifies for resubmission.  The existing `status` field is unchanged and is still returned.  This field is `null` or omitted if it has no value.  **This field will be present starting February 2, 2027.**

## Enum

* `VERIFIED` (value: `'VERIFIED'`)

* `UNVERIFIED` (value: `'UNVERIFIED'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


