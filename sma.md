from rqalpha.api import *

import talib

def init(context):

    context.s1 = "000001.XSHE"
    context.Enter_SMA = 200
    context.Exit_SMA = 5
    context.HIGH_RSI = 85
    context.LOW_RSI = 20
    context.RSI_PERIOD = 20

def handle_bar(context, bar_dict):
    prices = history_bars( context.s1, context.TIME_PERIOD + 1, '1d', 'close')
    Enter_SMA = talib.SMA(prices,  timeperiod=context.Enter_SMA)
    Exit_SMA = talib.SMA(prices, timeperiod=context.Exit_SMA)
    RSI_C=talib.RSI(prices, timeperiod=context.RSI_PERIOD)[-1]
    cur_position = context.portfolio.positions[context.s1].quantity
    shares = context.portfolio.cash / bar_dict[context.s1].close
    if Exit_SMA[-1] is None or Enter_SMA[-1] is None or RSI_C[-1] is None:
        return
