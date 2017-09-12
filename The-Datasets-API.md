# The Dataset Classes

Ovation provides classes for accessing several datasets through the same API. The dataset files are expected to be located in `/data/datasets/<dataset-name>`. Each dataset is divided in three splits: `train`, `validation` and `test`. The section

# Examples

## Getting a batch

The code below initializes an object of the type `Acner`. `Acner` is one of the 14 datasets supported by Ovaion. (you can get an overview of the supported datasets in the section
[Supported Datasets](https://github.com/mindgarage/Ovation/wiki/The-Datasets-API#supported-datasets)
below.)

```python
# Instantiates a new element of the class of the dataset
acner = Acner()

# You can use the variable `epochs_completed` for 
while acner.train.epochs_completed < 10:

    # You can get a new batch with `next_batch()`
    train_batch = acner.train.next_batch(
                             # By default, the batch size is always 64
                             batch_size=64,
                             # `pad` makes sense for sequences. Here
                             # we pad the sequences with an invalid
                             # character so that all instances of the
                             # batch have 40 elements
                             pad=40,
                             # If `one_hot` is not True, we get only
                             # a sequence of numbers with the index
                             # of each word of the sequence in the
                             # vocabulary.
                             one_hot=True)

    # do something with the batch. E.g.,
    train_step(train_batch.sentences,
               train_batch.pos,
               train_batch.ner)
```

# Supported Datasets


table columns: Name, description, task, license

Small description of each Dataset