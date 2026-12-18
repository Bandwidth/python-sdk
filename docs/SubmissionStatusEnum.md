# SubmissionStatusEnum

The status of the most recent verification submission for the toll-free number, separate from the verification status of the number itself (see `verificationStatus`).  - `PENDING`: The submission is pending a decision. - `BW_VETTING_SUCCESS`: The submission has passed Bandwidth's vetting. - `APPROVED`: The submission was approved. - `REJECTED`: The submission was rejected.  A pending submission does not change `verificationStatus`, and a rejected one does not always change it. A verified number can have `verificationStatus` `VERIFIED` with `submissionStatus` `PENDING`, or with `REJECTED` if the rejection came from Bandwidth's review or while the submission still qualifies for resubmission. See `verificationStatus`.  The existing `status` field is unchanged and is still returned.  This field is `null` or omitted if it has no value.  **This field will be present starting February 2, 2027.**

## Enum

* `PENDING` (value: `'PENDING'`)

* `APPROVED` (value: `'APPROVED'`)

* `REJECTED` (value: `'REJECTED'`)

* `BW_VETTING_SUCCESS` (value: `'BW_VETTING_SUCCESS'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


