# gh-action-workflow-s3-upload
Reusable Workflow for GitHub Actions to upload an item to S3 and handle clearing out excess files (e.g. in the case of React app hashed filenames).

It runs `aws s3 sync artifact/ s3://<bucket_name>/ --delete`: the bucket ends up holding exactly what the artifact holds.

## Inputs

| Input | Required | What it is |
|---|---|---|
| `artifact_name` | yes | The build artifact to upload |
| `bucket_name` | yes | The bucket |
| `aws_region` | yes | The bucket's region |
| `aws_role_arn` | yes | The IAM role to assume |
| `exclude` | no | Paths in the bucket the sync leaves alone, one pattern per line. Nothing is uploaded there and nothing there is deleted. For files that never come from the build, such as data uploaded once by hand. Empty by default. |

```yaml
- uses: enpicie/gh-action-workflow-s3-upload@v1.1.0
  with:
    artifact_name: frontend-dist
    bucket_name: ${{ steps.get-bucket.outputs.bucket_name }}
    aws_region: ${{ inputs.aws_region }}
    aws_role_arn: ${{ secrets.AWS_ROLE_ARN_S3_CLOUDFRONT }}
    exclude: |
      sprite-viewer/data/*
```

Patterns are `aws s3 sync --exclude` patterns, relative to the bucket root. The AWS CLI reference (https://docs.aws.amazon.com/cli/latest/reference/s3/sync.html) on `--delete`: "files excluded by filters are excluded from deletion."
