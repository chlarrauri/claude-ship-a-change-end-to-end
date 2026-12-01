# Notes
## Plan
I planned to add the PUT /users/:id route, update the store helper, validate the input, and handle unknown users with a 404 response.
I did not edit the plan before approving it.
## Model
I chose Haiku because it was suitable for this small feature and its validation and error-handling requirements.
## Commits
I used only one commit because all the changes are related to the same requirement.
## Review
Claude reviewed the diff and sent requests to the endpoint beyond the provided tests. It found no blocking bugs, so the review led to no code changes. It confirmed that these paths were already correct:

- **Update:** a valid PUT returns 200, and a later GET returns the new values. Extra fields in the body are ignored, so a request cannot change a user's `id`.
- **Validation:** missing, null, blank, or non-string fields, a malformed email, and an empty or non-JSON body return 400 with an error message. Malformed JSON also returns 400.
- **Not found:** an unknown id (`9999`) and ids such as `abc`, `-1`, and `NaN` return 404 without crashing. Validation runs first, so an invalid body sent to an unknown id returns 400.

It also noted these limitations, which were left as they are:

- `Number()` parses ids loosely, so `/users/0x1` and `/users/1.0` both match user 1. The existing GET route parses ids the same way, so a fix should cover both.
- Malformed JSON returns Express's default error page instead of a JSON error. This comes from the shared app setup, not from this route.
- The email check is light: it accepts `a@b`.