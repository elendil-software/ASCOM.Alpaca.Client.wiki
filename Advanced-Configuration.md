# Advanced Configuration

```
//without logger and with default CommandSender
ITelescope telescope = new Telescope(configuration);

//with logger and default CommandSender
var serilogLogger = new LoggerConfiguration().CreateLogger();
ASCOM.Alpaca.Client.Logging.ILogger logger = new SerilogAdapter(serilogLogger);
telescope = new Telescope(configuration, logger);

//with ClientTransactionIdGenerator with default CommandSender 
IClientTransactionIdGenerator clientTransactionIdGenerator = new ClientTransactionIdGenerator();
telescope = new Telescope(configuration, clientTransactionIdGenerator);

//with ClientTransactionIdGenerator with default CommandSender, with logger
telescope = new Telescope(configuration, clientTransactionIdGenerator, logger);

await telescope.UnparkAsync();
await telescope.SlewToCoordinatesAsync(9.9517788, 68.98033);
```