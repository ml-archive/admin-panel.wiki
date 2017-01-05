Create public routes
```
drop.group(Middlewares.unsecured) { unsecured in
    unsecured.grouped("/").collection(LoginRoutes(droplet: drop, config: AdminPanel.Configuration.shared!))
}
```

Create protected routes (requires to be logged in)
```
drop.group(Middlewares.secured) { secured in
    secured.grouped("/admin/dashboard").collection(DashboardRoutes(droplet: drop))
    secured.grouped("/admin/backend_users").collection(BackendUsersRoutes(droplet: drop))
    secured.grouped("/admin/backend_users/roles").collection(BackendUserRolesRoutes(droplet: drop))
}
```