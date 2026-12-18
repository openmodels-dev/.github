<p align="center">
  <img src="https://raw.githubusercontent.com/openmodels-dev/openmodels/main/docs/logoOpenmodels.svg" alt="OpenModels" width="120">
</p>

<h1 align="center">OpenModels</h1>

<p align="center">
  <em>Safe, pickle-free serialization and sharing of scikit-learn models.</em>
</p>

<p align="center">
  <a href="https://pypi.org/project/openmodels"><img src="https://img.shields.io/pypi/v/openmodels" alt="PyPI version"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
  <a href="https://openmodels-dev.github.io/openmodels/"><img src="https://img.shields.io/badge/docs-openmodels--dev.github.io-blue" alt="Docs"></a>
</p>

---

OpenModels saves fitted scikit-learn models as transparent, human-readable files (JSON, MessagePack or YAML)
instead of pickles. The files hold no code, so loading a model reads data and can't run anything. Each file
carries a content fingerprint, and loading refuses a file whose content doesn't match it.

```bash
pip install openmodels
```

```python
from openmodels import SerializationManager, SklearnSerializer

manager = SerializationManager(SklearnSerializer())
manager.save(model, "model.json")
model = manager.load("model.json")
```

## Projects

| Repository | What it is |
|---|---|
| [**openmodels**](https://github.com/openmodels-dev/openmodels) | The core library: serialize and load scikit-learn models without pickle. |
| [**openmodels-hub**](https://github.com/openmodels-dev/openmodels-hub) | Adds `pull`, `search` and `store` to the `openmodels` command, to get models from model stores on GitHub. |
| [**openmodels-store-template**](https://github.com/openmodels-dev/openmodels-store-template) | A template to start your own model store: a GitHub repository of models and their catalog. |

## Links

- Documentation: <https://openmodels-dev.github.io/openmodels/>
- PyPI: <https://pypi.org/project/openmodels/>
- Issues and ideas: open them in the repository they concern.

---

<p align="center">
  Created and managed by <a href="https://github.com/Gnpd">@Gnpd</a>.
</p>
