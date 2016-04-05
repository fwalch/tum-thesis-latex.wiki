# General hints

If you have LaTeX-related questions, check out the [TeX Stack Exchange page](https://tex.stackexchange.com/). Some resources to learn LaTeX are the [ShareLaTeX knowledge base](https://www.sharelatex.com/learn) and the [LaTeX Wikibook](https://en.wikibooks.org/wiki/LaTeX).

# Tips & tricks

 * @bishwahang shared a way to include SVG vector graphics in LaTeX documents; see [#12](https://github.com/fwalch/tum-thesis-latex/pull/12).

# Hints for Fedora

To use `biber` as bibliography backend, add this file to `/etc/yum.repos.d/`:

    [cbm-Biber]
    name=Copr repo for Biber owned by cbm
    baseurl=http://copr-be.cloud.fedoraproject.org/results/cbm/Biber/fedora-$releasever-$basearch/
    skip_if_unavailable=True
    gpgcheck=0
    enabled=1