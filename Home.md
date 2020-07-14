What is this repo and why is it here?

To create a python system to be able to historically simulate and test an algorithmic trading system which relies on historical price data.

The main purpose of this is to understand how to go about testing a strategy, rather than creating a specifically great strategy. Note that the strategy in strategy.py is only actually profitable when one assumes 0 commission, fees or bid/ask spread. The entry condition also fails to beat random entry significantly in the entryTest.py application.

Main Applications:
strategy.py - Here one can define their entry and exit conditions as well as the static data used in other apps for optimising and testing
entryTest.py - The app performs a series of tests to determine whether the entry condition is actually a good one, details in app
optimise.py - Optimises any parameters which are used in your strategy using brute force method and some multi processing.
walkForward.py - Performs a walk forward simulation using pre-optimised parameters, outputting a number of test statistics from test and a baseline of simply holding 1 trade of all selected tickers over the entire period.

There are many known and far more unknown issues and restrictions with the apps.