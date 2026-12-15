# NOTICE 14 December 2026

**Base image retirement**
This repository no longer builds or updates `base-main`. Universal Blue's desktop images in this repository now build on `quay.io/fedora-remix-atomic-desktops-preview`, which does not provide a `base` variant. Existing tags remain published. Installed systems are not migrated automatically.

For new builds, use `silverblue-main` or `kinoite-main`, or look for other variants such as Sway and XFCE in the [Fedora Remix Atomic Desktops preview registry](https://quay.io/organization/fedora-remix-atomic-desktops-preview). For a minimal image without a desktop, use `quay.io/fedora/fedora-bootc`.

With the switch to Fedora Remix, `silverblue-main` and `kinoite-main` use generic logos and no longer bundle Toolbox, Firefox, or Fedora-specific backgrounds and browser presets.

# NOTICE 7 November 2026

**NVIDIA image retirement**
This repository no longer builds or updates `base-nvidia`, `silverblue-nvidia`, or `kinoite-nvidia`, following the year-old decision in [#927](https://github.com/ublue-os/main/issues/927). Existing published tags will not receive further updates. This change does not automatically migrate installed systems.

Aurora, Bazzite, and Bluefin all provide NVIDIA desktop images. For something closer to the deprecated images, [BlueBuild Base Images](https://github.com/blue-build/base-images) provides alternatives. For custom Universal Blue images, see [Adding NVIDIA drivers in image-template](https://github.com/ublue-os/image-template#adding-nvidia-drivers). NVIDIA akmods images and their bundled installer remain available; only the standalone NVIDIA images built here are retired.

# NOTICE 22 October 2026: 
fcitx5 has been removed from the image in favor of using the more up to date flatpak. See [here](https://linux.kde.org/docs/cjkv-input/#fixing-compatibility-issues) and [here](https://flathub.org/en/apps/org.fcitx.Fcitx5) for more information.

# NOTICE 15 October 2025: 
The deprecated sway, budgie, and cosmic images have now been removed, see [#927](https://github.com/ublue-os/main/issues/927)

# Main

[![build-latest](https://github.com/ublue-os/main/actions/workflows/build-latest.yml/badge.svg)](https://github.com/ublue-os/main/actions/workflows/build-latest.yml)

A common main image for all other uBlue images, with minimal (but important) adjustments to Fedora. <3

Deprecation Notice: Universal Blue is trimming support for intermediate images (such as those built in main) which are not used in our project's final images (Aurora, Bazzite, Bluefin).

This repo builds Kinoite and Silverblue images.

# Documentation

- [Main website](https://universal-blue.org)
- [Documentation](https://universal-blue.org/documentation.html)
- [Scope document](https://universal-blue.org/mission.html)
