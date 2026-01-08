# n8n_autodeployment_workflows
Containerized n8n workflows for portability and no-interaction deployment

## Usage:
The image works simply by exporting the N8N `Workflows` to the `n8n_workflows` directory, and then loading those `Workflows` into the N8N system when building the Docker image.


#### Disclaimer
The values ​​of the `id` and `workflowId` fields in the `workflow.json` file must be changed to `null`, as problems may occur with SQLite when starting N8N.

## Deployment:

#### Build

```
sudo docker build --no-cache -t extract_agent:latest .
```

#### Execute
```
sudo docker run -it --rm -p 5678:5678 extract_agent:latest
```