## Merge files into one as .txt or any other extension

Get-ChildItem -Recurse -File -Path . -Include *.svelte,*.css,*.scss,*.ts,*.md | ForEach-Object { "==== $($_.FullName) ===="; Get-Content $_ } | Out-File combined.txt

(with output folder name below)

$folder = Split-Path -Leaf (Get-Location); Get-ChildItem -Recurse -File -Path . -Include *.svelte,*.css,*.scss,*.ts,*.md,*.json,*.tsbuildinfo | ForEach-Object { "==== $($_.FullName) ===="; Get-Content $_ } | Out-File "$folder-combined.txt" -Encoding utf8



***


