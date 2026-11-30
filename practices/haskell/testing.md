# Testing

This describes various testing practices which are in use in the Cardano project, along with examples for reference and links to commonly used libraries.

## Unit testing

Unit testing is standard practice in the industry and Cardano is no exception.

### Libraries

- [`tasty`](https://hackage.haskell.org/package/tasty): a straightforward testing framework, with many libraries that provide additional functionality
- [`hspec`](https://hackage.haskell.org/package/tasty): another testing framework, with a BDD-style specification style

## Property-based testing

Cardano makes extensive use of property-based testing. 
We believe it to be an excellent technique that allows us to get much higher testing assurance that we would be able to otherwise.

### Examples

- [`cardano-ledger`](https://github.com/input-output-hk/cardano-ledger) uses QuickCheck to generate both transactions and "traces", in order to test the ledger rules.

### Libraries

- [`QuickCheck`](https://hackage.haskell.org/package/QuickCheck): the original property-based testing library
- [`hedgehog`](https://hackage.haskell.org/package/hedgehog): a more recent property-based testing library
- [`quickcheck-dynamic`](https://hackage.haskell.org/package/quickcheck-dynamic): a library for testing stateful systems using QuickCheck

## Conformance testing

Often our projects have specifications or research documents as well as an implementation.
It is useful to test whether the specification conforms to the implementation.
This sort of test suite is also useful if there are multiple implementations, as they can all share the use of the conformance test suite.

### Examples

- [plutus](https://github.com/input-output-hk/plutus) has a hand-written conformance test suite.

## Simulation testing

Concurrent and networked code can suffer from non-determinism and timing-dependent bugs that are difficult to reproduce in `IO`.
To test concurrent Haskell deterministically and without real-time delays, Cardano uses simulation testing.

The [`ouroboros-network`](https://github.com/IntersectMBO/ouroboros-network) project uses [`io-classes`](https://hackage.haskell.org/package/io-classes) and [`io-sim`](https://hackage.haskell.org/package/io-sim) for this purpose:

- **`io-classes`** defines typeclasses for concurrency, STM, and time (such as `MonadFork`, `MonadSTM`, and `MonadTimer`). Writing code polymorphic over a monad `m` constrained by these classes allows the exact same implementation to run in `IO` in production and in `IOSim` in tests.
- **`io-sim`** provides `IOSim`, a pure, deterministic simulator with virtual time. Running a simulation with `runSimTrace` produces an execution trace (`SimTrace`) containing scheduling, timer, and user-emitted trace events, allowing tests to inspect the trace and assert properties about event ordering, outcomes, and simulated timestamps.

### Illustrative pattern

The following snippet is an **illustrative example** (not an existing upstream test) showing how a simulated timeout can be tested deterministically in `IOSim` without waiting in real wall-clock time:

```haskell
-- Production code polymorphic over io-classes
waitWithTimeout :: (MonadTimer m, MonadSay m) => DiffTime -> m a -> m (Maybe a)
waitWithTimeout limit action = do
  res <- timeout limit action
  when (isNothing res) $ say "timed out"
  pure res

-- Test asserting on the IOSim execution trace
prop_timeoutTrace :: Bool
prop_timeoutTrace =
  let trace = runSimTrace $ waitWithTimeout 5 (threadDelay 10)
      msgs  = selectTraceEventsSay trace
  in msgs == ["timed out"]
```

### References

- Philipp Kant, [Concurrent Programs in Haskell](https://media.ccc.de/v/bob2022-concurrent-programs-in-haskell-kant) (BOB 2022)
- Armando Santos, [Well-Typed Advanced Track: IOSim Workshop](https://well-typed.com/blog/2022/06/well-typed-advanced-track-zurihac-2022/) (ZuriHac 2022)
