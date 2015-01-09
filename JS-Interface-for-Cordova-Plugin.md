    //
    //  NeumobVpnManager.js
    //


    var exec = require('cordova/exec');

    module.exports = {
        // to check whether VPN is capable
        isVpnCapable: function(success, error, options) {
            cordova.exec(success, error, "NeumobVpnManager", "isVpnCapable", [options]);
        },
        // to check whether VPN is currently running
        isUp: function(success, error, options) {
            cordova.exec(success, error, "NeumobVpnManager", "isUp", [options]);
        },
        // register functions to be called when the vpn connection's state or error state change
        // possible states: Refer to VpnStatus.ConnectionState (in OpenVPN)
        listen: function(onStateChange, onErrorStateChange, options) {
            cordova.exec(onStateChange, onErrorStateChange, "NeumobVpnManager", "listen", [options]);
        },
        // pause vpn
        pause: function(success, error, options) {
            cordova.exec(success, error, "NeumobVpnManager", "pause", [options]);
        },
        // stop VPN
        stop: function(success, error, options) {
            cordova.exec(success, error, "NeumobVpnManager", "stop", [options]);
        },
        // start VPN
        start: function(success, error, options) {
            cordova.exec(success, error, "NeumobVpnManager", "start", [options]);
        },
        // check status of VPN
        status: function(success, error, options) {
            cordova.exec(success, error, "NeumobVpnManager", "status", [options]);
        }
    };

In case of globalization, **all messages** for notification / notification ticker message should be sent via options.

For example when starting app, we want to do similar to this:

    cordova.plugin.NeumobVpnPlugin.start(function(data){
        //success
    }, function(err){
        //options
    }, {
       msgTickerForAuth: "Authenticating",
       msgTickerForConnected: "Neumob Connected",
       msgTickerForWaiting: "Waiting for server reply",
       msgNotification: "...."
    });
