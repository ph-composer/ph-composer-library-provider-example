<p>
  <a href="https://ph-composer.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ph-composer/ph-composer-design-system/main/design-system/assets/lockups/lockup-suite-horizontal-dark@2x.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ph-composer/ph-composer-design-system/main/design-system/assets/lockups/lockup-suite-horizontal@2x.png" />
      <img alt="PH-Composer" src="https://raw.githubusercontent.com/ph-composer/ph-composer-design-system/main/design-system/assets/lockups/lockup-suite-horizontal@2x.png" width="260" />
    </picture>
  </a>
</p>

# PH-Composer Library Provider Example

A separate SketchUp extension that registers two synthetic Materials through [PH-Composer](https://github.com/ph-composer/ph-composer-skp)'s public provider contract. The values illustrate the contract and are not product specifications. The provider needs no account, network connection, or PH-Composer source changes.

[PH-Composer for SketchUp](https://github.com/ph-composer/ph-composer-skp) ·
[Library provider guide](https://github.com/ph-composer/ph-composer-skp/blob/main/docs/LIBRARY_PROVIDER_EXAMPLE.md) ·
[Library file format](https://github.com/ph-composer/ph-composer-skp/blob/main/docs/LIBRARY_FILE_FORMAT.md) ·
[Website](https://ph-composer.com)

> **Requirements:** Requires a PH-Composer development build with the Library and Assemblies features and contract version 1. This example uses the Library API under development in [PH-Composer](https://github.com/ph-composer/ph-composer-skp). The Ruby source is compatible with Ruby 2.7. This repository does not establish a public SketchUp support or extension-release claim.

## Install

Copy `bldgtyp_example_library.rb` and the sibling `bldgtyp_example_library/` directory into your SketchUp Plugins directory. Enable PH-Composer, then enable **BLDGTYP Example Library** in Extension Manager. Its two records appear under the **BLDGTYP synthetic example** provider.

If the example loads before PH-Composer finishes, it prints a diagnostic and registers nothing. After PH-Composer finishes, enable the example or call this in the Ruby Console:

```ruby
BldgtypExampleLibrary.activate
```

Duplicate registration is refused. The provider serves Materials only.

## Panel-closed walkthrough

Open a synthetic Model, close the PH-Composer panel, and load this repository's `walkthrough.rb` in SketchUp's Ruby Console using its actual absolute path:

```ruby
load "/absolute/path/to/ph-composer-library-provider-example/walkthrough.rb"
proof = BldgtypExampleLibraryWalkthrough.run
raise "Example failed" unless proof.fetch("passed")
```

The walkthrough connects to the active Model with explicit grants, loads the provider through the setup API and lists its records, previews and applies one Material copy using the revision and proposal digest, then reads it back. The first copy is one Model operation. An unchanged prior copy is reused without a write; a conflicting local record requires review before the script proceeds. The copied record remains editable in the Model. Use SketchUp Undo to reverse a new copy.

## Files and validation

| File | Role |
| --- | --- |
| `bldgtyp_example_library.rb` | SketchUp extension loader. |
| `bldgtyp_example_library/install.rb` | Declares the feature and registers the provider. Its list is hard-coded synthetic data in SI, returns immutable batches, and never receives a Model. |
| `walkthrough.rb` | Exercises the public setup, listing, preview, copy, and read-back API with the panel closed. |

PH-Composer's `tests/example_library_provider_test.rb` exercises early-load diagnostics, the shared provider contract, duplicate and incompatible registration, unsupported kinds, and copy/reuse read-back. For a syntax check, run `ruby -c` on each of the three Ruby files with Ruby 2.7.

## Related repositories

- [`ph-composer-skp`](https://github.com/ph-composer/ph-composer-skp): PH-Composer for SketchUp extension and public provider contract
- [`ph-composer-design-system`](https://github.com/ph-composer/ph-composer-design-system): Design tokens, panel guidelines, and trademark rules
- [`ph-composer.github.io`](https://github.com/ph-composer/ph-composer.github.io): Public website at [ph-composer.com](https://ph-composer.com)

## License and contributions

Copyright 2026 BLDGTYP, LLC and contributors. Code and documentation are licensed under [AGPL-3.0-or-later](LICENSE). Contributions use the [Developer Certificate of Origin](DCO.md); sign off every commit with `git commit -s`. Do not contribute licensed or private project data.

Started by [BLDGTYP, LLC](https://www.bldgtyp.com).
