<ul>
  <li>Top level page
    <ul>
      <li>Sub-page</li>
      <li>Sub-page two</li>
    </ul>
</li>
</ul>

name: Wiki Content Sync

on:
  push:
    branches:
      - master
      - main
    paths:
      - "docs/**"
  repository_dispatch:
    types: [docs]
  workflow_dispatch:
  gollum: