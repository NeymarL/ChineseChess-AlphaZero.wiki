## Distributed Mode

If you are running in distributed model (with `--distributed` flag) from source code or running with the self-play client, you can view the record easily from our [website](https://cczero.org/) (just click the filename).

## Otherwise

You need to watch it with other tools. However, the training records are not recorded in standard format (such as PGN file), you should transfer it to standard format first. The good news is that the `CChessEnv` class in `environment/env.py` actually has the transfer functionality.

**Instructions**

1. Download the [script](https://gist.github.com/NeymarL/4f0222a83b41c623bf933e2ee3bdd892) and put it into `envrionment` folder.
2. Modify the path in the script.
3. Copy `lib/data_helper.py` into `environment` folder.
4. Run `python convert2pgn.py`.

By now, you have `pgn` files and can view it visually in many tools.
