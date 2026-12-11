# Windows Python: Hotel guest check

Here is a Windows Python project in Python that handles this case. Confirms the guest at the front desk against their ID photo.

Front desk takes a selfie, the match runs against the document photo from check-in.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

Thanks for reading. Pull requests with small fixes are fine.
