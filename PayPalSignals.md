There are problems with the current set of signals in django-paypal:

* Missing signals for important events
* Misleading signals. For example, 'payment_was_successful' fires even when 'payment_status=Failed', which is pretty confusing.

I want to address these in future versions. I would like to remove 'payment_was_successful' altogether (since it is misleading and the name is too vague.), and replace with 'payment_was_confirmed', and either: signals for every payment_status, or, more likely, a more general signals like 'payment_notification' which covers everything else.

We need a deprecation path so that if 'payment_was_successful' has any subscribers, a warning will be issued.

Please edit this page with more ideas.