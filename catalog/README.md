<!-- @author kongweiguang -->
# Directory trust anchor

The `catalog-v1` Release uses `v1-publisher.pub` as its signing trust anchor. Keep this public key in the reviewed commit pinned by `KERMINAL_SIGNER_SHA`; it must match the `KERMINAL_CATALOG_MINISIGN_KEY` secret in the protected `catalog-signer` environment. No private key belongs in this repository.
