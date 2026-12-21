The supported product version pattern is `.*`.

QSentry helps identify IP addresses associated with proxies, VPNs, or known
fraud. It combines Qintel's deep and dark web research with data from commercial
anonymization services.

The default API endpoint is `https://api.qsentry.qintel.com` on TCP port 443.
When no proxy is configured, requests can fail with `no host given` before
connecting. This can affect the default endpoint and custom URLs set in `remote`.

See [Qintel's integration documentation](https://docs.qintel.com/integrations/overview)
for more information. Contact Qintel sales at contactus@qintel.com or support at
integrations-support@qintel.com.
