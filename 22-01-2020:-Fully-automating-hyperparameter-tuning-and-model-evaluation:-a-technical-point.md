When people want to automate hyperparameters tuning and model evaluation, [Talos](https://github.com/autonomio/talos) comes on top in terms of intuitive, easy-to-learn, highly permissive access to critical hyperparameter optimization capabilities. Key features include:

* Automated hyperparameter optimization
* Single-line optimize-to-predict pipeline [talos.Scan](https://autonomio.github.io/talos/#/Scan)
* Pseudo, Quasi, and Quantum Random search options
* Grid search
* Probabilistic optimizers
* Model candidate generality evaluation
* Live training monitor
* Experiment analytics

Talos works with a Tensorflow or a pyTorch backend.
Talos comes with metrics and plots to find the best configuration as depicted [here](https://towardsdatascience.com/hyperparameter-optimization-with-keras-b82e6364ca53). This example has been adapted to work with pynet [here](https://github.com/neurospin/pynet/blob/master/examples/tuning/breast_cancer.py).