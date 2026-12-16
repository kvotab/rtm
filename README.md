# Reactive Transport

Specify and solve reactive transport models in the browser: write the reactions
in the usual way, choose a batch reactor or add diffusion and advection, and
integrate with a stiff solver on an analytic sparse Jacobian built from your
own reaction set. Waters and runs go to and from PHREEQC, which runs in the
page, and a model can be swept, fitted and run under uncertainty.

**On the web:** <https://kvotab.se/rtm.html>

This repository holds Reactive Transport on its own: the page `rtm.html` and
its folder `rtm/`, with the files of the site that they use, at the same paths
as in [kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io),
the site's own repository. It is made from there by a script, so changes and
issues go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/rtm.html>. [rtm/README.md](rtm/README.md) says
more: what is in the folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
