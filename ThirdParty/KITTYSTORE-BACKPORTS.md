# Embedded KittyStore backports

- SideStore [0dd743f](https://github.com/SideStore/SideStore/commit/0dd743f75afc358b0ba4a002feb5f19474492371): retain the URLSession download before returning from the callback. The existing embedded code keeps responsibility for progress, HTTP errors and cleanup.
- Feather [7078b05](https://github.com/claration/Feather/commit/7078b053c0af262809a48e4d3898d42b0d35fedf): fill missing fields in older saved options from current defaults. This does not take the upstream entitlement merge; certificate-only normalization remains in place.

These are selective backports, not a replacement of the embedded apps or a change to the upstream snapshot stamps.
