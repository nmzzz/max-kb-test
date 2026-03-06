# max-kb-test
max-rb-test


	err := svc.EnableUser(ctx, "cn=test,cn=users,dc=example,dc=local")
	assert.NoError(t, err)
	user, _ := repo.GetBySAMAccountName(ctx, "test")
	assert.True(t, user.Enabled)

	// Disable
	err = svc.DisableUser(ctx, "cn=test,cn=users,dc=example,dc=local")
	assert.NoError(t, err)
	user, _ = repo.GetBySAMAccountName(ctx, "test")
	assert.False(t, user.Enabled)

	// Несуществующий пользователь
	err = svc.EnableUser(ctx, "cn=nonexistent,dc=example,dc=local")
	assert.ErrorIs(t, err, ad.ErrUserNotFound)


  ![Логотип MaxKB](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcScowzTKeok-h0xUc8EhjoddzEo3SGw_2LImA&s)
