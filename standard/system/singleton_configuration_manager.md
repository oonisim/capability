# Singleton configuration manager

## Objective

Prevent hidden dependencies on configuration sources. When a source moves or its format changes, only the configuration manager should need to change.

## Guiding principles

Keep configuration separate from component logic. A component receives its settings as explicit inputs. Looking them up creates a hidden dependency on where and how they are stored. Keep secrets separate from public configuration.

## Decision

The configuration manager is the single authority for public settings (Singleton). Its public interface hides how it obtains those settings (Facade).

Only the director knows that interface. The director requests the settings each component needs and injects them into that component. A component may consume the input its caller supplies, but must never look up the manager’s sources or read its generated aggregate.
