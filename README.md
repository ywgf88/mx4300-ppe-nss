# MX4300 PPE-NSS Builder

This fork builds Linksys MX4300 sysupgrade firmware from
[JuliusBairaktaris/Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder),
using its PPE wired acceleration and NSS Wi-Fi data path.

## Build

GitHub Actions builds only `qualcommax/ipq807x` for
`linksys_mx4300`. Open the **Actions** tab and run **Build** with
**Run workflow**, or push a change to the device config, patches, or build
workflow. Successful builds publish a Release with the sysupgrade image,
checksums, build information, and ImageBuilder.

The first build can take several hours. GitHub may require enabling Actions
for a newly forked repository. Releases contain sysupgrade images, not factory
images; use an existing compatible OpenWrt installation and retain a recovery
path before upgrading.

## Acceleration

Wired routing/NAT acceleration uses the upstream PPE and fw4 flowtable
configuration. Wi-Fi acceleration uses the builder's NSS Wi-Fi driver and
firmware. This project intentionally does not include LiBwrt's
`qca-nss-drv-qdisc`, `sqm-scripts-nss`, or NSS load page: those packages
belong to a different NSS driver stack. SQM uses the PPE-compatible upstream
configuration.

## Packages

The MX4300 profile adds Passwall2 with sing-box, LuCI monitoring and
management tools, USB storage/network support, WireGuard, and Tailscale.
Third-party feeds are currently tracked from their `main` branches.

The app2_data partition is not formatted or mounted automatically by this
project. Back up its contents before adding any partition migration.
