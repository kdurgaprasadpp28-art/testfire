name: DAST Scan (OWASP ZAP)

on:
  workflow_dispatch:

jobs:
  zap_scan:
    runs-on: ubuntu-latest

    steps:
      - name: Run ZAP Baseline Scan
        uses: zaproxy/action-baseline@v0.10.0
        with:
          target: "http://demo.testfire.net"
          cmd_options: "-a"
          fail_action: ignore
          artifact_name: zap_report

      - name: List workspace files
        run: ls -R .

      - name: Upload ZAP Report
        uses: actions/upload-artifact@v4
        with:
          name: dast-report
          path: "**/*.html"
