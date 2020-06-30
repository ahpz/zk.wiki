#!/usr/bin/env python
# -*- coding: utf-8 -*-
# @license : Copyright(C), ByteDance Inc. All rights reserved.
""" module desc"""
#https://site.bytedance.net/docs/4319/5940/usecase/
import json
from kazoo.client import KazooClient
from kazoo.client import DataWatch
from kazoo.client import ChildrenWatch
#from kazoo import security
"""
    model
"""


class ZkProxy(object):
    """
    pass
    """
    def __init__(self, hosts):
        self.hosts = hosts  # 10.231.141.228:2181 10.231.141.234:2181 10.231.146.206:2181 10.231.146.223:2181 10.231.150.200:2181
        self.user = 'zk_statistics_i18n'
        self.password = '20200629'
        #self.default_acl = security.make_acl('digest', '{0}:{1}'.format(self.user, self.password), read=True, create=True, admin=True)
        self.client = KazooClient(self.hosts)

    def __getattr__(self, item):
        return getattr(self.client, item)


if __name__ == "__main__":
    """
    pass
    """
    hosts = '10.231.141.228:2181' # 10.231.141.234:2181 10.231.146.206:2181 10.231.146.223:2181 10.231.150.200:2181
    zk = ZkProxy(hosts)
    zk.start()
    zk.add_auth('digest', 'zk_statistics_i18n:20200629')
    # 创建节点
    zk.ensure_path("/rpc")
    addr1 = json.dumps({
        "host": "127.0.0.1",
        "port": 8001
    })
    addr2 = json.dumps({
        "host": "127.0.0.1",
        "port": 8002
    })
    # # 创建节点并在节点保存数据 ephemeral表示是否是临时节点, 是否是顺序节点
    # zk.create("/rpc/server", addr1.encode(), ephemeral=True, sequence=True)
    # zk.create("/rpc/server", addr2.encode(), ephemeral=True, sequence=True)
    # # 获取子节点列表
    # children = zk.get_children("/rpc")
    # # 获取子节点列表
    # children = zk.get_children("/rpc")
    # # 获取某个节点中保存的数据和状态
    # data, state = zk.get("/rpc/" + children[0])
    # print("某个节点的data:", data)
    from kazoo.client import ChildrenWatch
    @ChildrenWatch(client=zk, path="/rpc", send_event=True)
    def func(children, event):
        print(event)
        print(event.__dict__)
        print("节点数据发生变化")
        print(zk.get_children("/rpc"))
        return children


    # 监视在获取数据的时候set
    n_children = zk.get_children("/rpc", watch=func)
    import time
    while True:
        time.sleep(10)
