Architected a console-based Java banking application using a 5-package layered design (app, domain, exceptions, repository, service, and util) to separate CLI orchestration, core models, in-memory persistence via HashMap-backed repositories, and business logic behind a BankService interface.

Implemented end-to-end account lifecycle and ledger workflows—including opening SAVINGS and CURRENT accounts with formatted AC000001 identifiers, deposits, withdrawals, peer-to-peer transfers with dual TRANSFER_IN/TRANSFER_OUT audit entries, chronological statements, and customer-name search using Java Streams.

Enforced input integrity and domain guardrails through a generic @FunctionalInterface Validation<T> utility and custom unchecked exceptions (ValidationException, AccountNotFoundException, and InsufficientFundsException) to prevent self-transfers, invalid amounts, and overdrafts.
