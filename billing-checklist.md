# Billing checklist

- [ ] Plan names and prices written in one place the code reads from
- [ ] Trial length decided; what happens on day trial+1 written down
- [ ] Webhook handler is idempotent (same event twice = no double effect)
- [ ] Webhook signature verified
- [ ] Subscription state stored locally, refreshed from webhooks, not polled per request
- [ ] Cancel flow works without emailing support
- [ ] Failed payment: grace period and emails decided
- [ ] Refund policy page linked from checkout
- [ ] Test mode run end to end: sign up, pay, upgrade, cancel, refund
- [ ] Tax handled (merchant of record, or your own registration)
