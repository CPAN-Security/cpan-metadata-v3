# Metadata v3 Directory

The "metadata directory" is a subdirectory in the root of the distribution and software repository named `.well-known/CPAN-META`.

All files and subdirectories saved in the metadata directory will have [well-known names](well-known-names.md).

The metadata *should never* be added as `x_` keys to the `META.yml` and `META.json` files.
