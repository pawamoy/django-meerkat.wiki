Welcome to the django-meerkat wiki!

# Usage

django-meerkat uses
[django-suit-dashboard](https://github.com/Pawamoy/django-suit-dashboard)
to build admin pages. You should read the
[quick start](https://github.com/Pawamoy/django-suit-dashboard/wiki#quick-start)
section of django-suit-dashboard. Once you have created an app with a `sites.py`
in it, you can setup meerkat like this:

```python
from django.contrib.admin.sites import AdminSite
from django.conf.urls import url, include

from meerkat.logs.urls import logs_urlpatterns

from .views import HomeView


class DashboardSite(AdminSite):
    """A Django AdminSite to allow registering custom dashboard views."""
    def get_urls(self):
        urls = super(DashboardSite, self).get_urls()
        custom_urls = [
            url(r'^$', self.admin_view(HomeView.as_view()), name='index'),
            url(r'^logs/', include(logs_urlpatterns(self.admin_view))),
        ]

        del urls[0]
        return custom_urls + urls
```

And that's it! You can now visit your http://site/admin/logs URL to see the logs analysis.


# To do

- Finish writing real-time file-to-database log reader
- Write module for architecture analysis
