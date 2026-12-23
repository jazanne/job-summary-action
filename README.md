# Job summary action

Use this action to add a markdown summary to your job

![Example output](images/output.png)

## Example usage

```yaml
steps:
  name: Add job summary
  uses: jazanne/job-summary-action@v2
  with:
    # Use valid multiline markdown with expressions
    summary: |
      # Job summary

      Hi this is my summary with a list:
        - item 1
        - item 2

      Here is a link to my run: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
```

## Upgrading from v1

v2 writes the summary exactly as given. v1 passed it through the shell first, so:

- Remove any backslashes added to escape backticks (`` \` `` becomes `` ` ``), dollar signs or quotes
- Environment variables like `$GITHUB_SHA` are no longer expanded. Use an expression like `${{ github.sha }}` instead
