// Setup the route for handling 'special' posts
router.post('/special', function (req, res) {
    res.json({
        'msg': 'this was posted to /signup/special'
    });
});