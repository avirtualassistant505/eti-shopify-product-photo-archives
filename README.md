# ETI Shopify Product Photo Archives

This repository keeps stable GitHub release pages for large ETI Shopify product photo exports.

The release to look for is:

- `shopify-product-photos-20260422-163725`
- Release page:
  `https://github.com/avirtualassistant505/eti-shopify-product-photo-archives/releases/tag/shopify-product-photos-20260422-163725`

After downloading all release parts, reassemble them in PowerShell with:

```powershell
$parts = Get-ChildItem .\shopify-product-photos-20260422-163725.zip.part* | Sort-Object Name
$out = [System.IO.File]::Create("shopify-product-photos-20260422-163725.zip")
foreach ($part in $parts) {
  $bytes = [System.IO.File]::ReadAllBytes($part.FullName)
  $out.Write($bytes, 0, $bytes.Length)
}
$out.Close()
```

The release also includes:

- `manifest.json`
- `SHA256SUMS.txt`

Use the release page for the current download links.
