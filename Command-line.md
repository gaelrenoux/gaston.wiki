Run the assembled jar with:
```
java -jar target/scala-2.12/gaston-assembly-0.2-SNAPSHOT.jar --from problem.conf
```

# Command line options


| Long form  | Short form  | Description                                                                                                     |
|------------|-------------|-----------------------------------------------------------------------------------------------------------------|
| --from <f>       | -f | Input file (see input file definition). |
| --from-table <file> | -t | Import a table, use it to generate or complete the input file. Use in conjunction with --generate-input. |
| --generate-input    | -g | Instead of generating a schedule, outputs the input file. |
| --silent            | -s | Do not output anything until the program terminates. If no duration is defined, the program will never output its result. |
| ----seed <number>   |    | Global seed to use for randomization. Using the same seed twice produces the same results. |
| --debug |  | Debug mode: logs debug messages. Bad for performances. |
| --duration <d> | -d | Time limit on the execution, the best schedule will be displayed when it expires. Exemple values: '20 seconds', '15 minutes', '1 hour'. |
| --parallelism <p> | -p | How many improvement loops should run in parallel. Default is the number of available CPUs minus 1. |
| --help  |  | Print these informations. |
