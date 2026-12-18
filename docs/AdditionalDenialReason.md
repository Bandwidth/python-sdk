# AdditionalDenialReason


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status_code** | **int** | Reason code for denial. | 
**reason** | **str** | Explanation for why a verification request was declined. | 
**resubmit_allowed** | **bool** | Whether a Toll-Free Verification request qualifies for resubmission via PUT. | 
**rejection_code** | **str** | Code for the denial reason, as a string.  - Codes from Bandwidth&#39;s review have a &#x60;TF-&#x60; prefix (for example, &#x60;TF-4001&#x60;). - Codes from Bandwidth&#39;s third-party verification partner have no prefix (for example, &#x60;4001&#x60; or &#x60;1101&#x60;).  The numeric part matches the integer denial code returned alongside it.  For a list of rejection codes and what they mean, see [Bandwidth Toll-Free Vetting Rejection Reasons](https://www.bandwidth.com/support/en/articles/18182873-bandwidth-toll-free-vetting-rejection-reasons).  **This field will be present starting February 2, 2027.** | [optional] 

## Example

```python
from bandwidth.models.additional_denial_reason import AdditionalDenialReason

# TODO update the JSON string below
json = "{}"
# create an instance of AdditionalDenialReason from a JSON string
additional_denial_reason_instance = AdditionalDenialReason.from_json(json)
# print the JSON string representation of the object
print(AdditionalDenialReason.to_json())

# convert the object into a dict
additional_denial_reason_dict = additional_denial_reason_instance.to_dict()
# create an instance of AdditionalDenialReason from a dict
additional_denial_reason_from_dict = AdditionalDenialReason.from_dict(additional_denial_reason_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


