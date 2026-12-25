# Vehicle Listing Review API

A Flask backend for submitting vehicle listings and checking their review status. The API returns a listing ID as soon as it stores the submission and queues it for review. A separate Python worker checks whether the photo shows a vehicle and emails the seller the result. The project was developed for a cloud computing course.

## How a listing is reviewed

1. The seller submits an email address, a description, and a photo. The API uploads the photo to S3-compatible object storage, creates a MongoDB record with the state `processing`, and publishes the listing ID to RabbitMQ.
2. The worker reads the ID from the queue, looks up the photo URL, and sends it to Imagga for image tagging.
3. The worker approves the listing if the English tag `vehicle` has a confidence score of at least 50. For an approved listing, it saves Imagga’s highest-ranked tag as the category. For example, a qualifying `vehicle` tag can approve a photo whose top tag is `car`. If no `vehicle` tag meets the threshold, the worker rejects the listing.
4. The worker updates MongoDB and sends the seller an approval or rejection email through Mailgun. The seller can also check the result using the listing ID.

## API usage

With the Flask server running locally, submit a listing as multipart form data. Replace the image path with a local vehicle photo.

```bash
curl http://127.0.0.1:5000/postAd \
  -F 'email=seller@example.com' \
  -F 'description=2018 sedan with a sunroof' \
  -F 'file=@./vehicle.jpg'
```

The response is plain text and includes the new ID, for example `your advertisement was submitted successfully with id: 1`. Use the returned number to check the listing.

```bash
curl 'http://127.0.0.1:5000/getAd?id=1'
```

| Listing state | Lookup response |
| --- | --- |
| Processing | Plain-text message indicating that the listing is in the queue |
| Approved | JSON object with `id`, `email`, `description`, `image_url`, `category`, and `state` |
| Rejected | Plain-text rejection message |
| Unknown ID | Plain-text message indicating that the listing does not exist |

## Running locally

From the repository root, create a Python 3 virtual environment and install the dependencies.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install Flask Flask-PyMongo boto3 pika requests
```

Configure the integrations before starting either process. The application reads its settings from the Python modules listed below. For a public fork, load credentials from environment variables or a local secret store.

| Integration | Configuration |
| --- | --- |
| MongoDB | Set `CONNECTION_STRING` in both copies of `mongodb_module.py` to the same database deployment. Both services use the `flask_mongodb_atlas` database and `users_collection` collection. |
| RabbitMQ | Set `AMQP_URL` in `Service 1/rabbitMQ_send.py` and `Service 2/rabbitMQ_receive.py` to the same broker and virtual host. Both processes declare the queue named `hello`. |
| Object storage | In `Service 1/s3module.py`, configure the S3 endpoint, credentials, bucket name, and public base URL. The upload uses a public-read ACL so Imagga can fetch the image. |
| Imagga | Configure the API key and secret in `Service 2/imagga_module.py`. |
| Mailgun | Configure the sending-domain endpoint, API key, and sender address in `Service 2/mailgun_module.py`. |

Run the API and worker in separate terminals from the repository root, with the virtual environment active in each.

```bash
# Terminal 1 — submission and lookup API
python "Service 1/app.py"
```

```bash
# Terminal 2 — image review and email worker
python "Service 2/rabbitMQ_receive.py"
```
